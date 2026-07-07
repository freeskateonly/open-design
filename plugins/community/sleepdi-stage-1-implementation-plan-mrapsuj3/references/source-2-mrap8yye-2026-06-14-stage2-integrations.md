---
title: SleepDI Stage 2 «Интеграции» — Implementation Plan
project: sleepdi
status: draft
updated: 2026-06-14
depends: v0.1.0-stage1
---

# SleepDI Stage 2 «Интеграции» — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Авто-детект первого утреннего события из календаря (EventKit), чтение стадий сна и персонального цикла из HealthKit, лента ночи на реальных данных, SwiftData вместо UserDefaults, обработка ошибок/пустых состояний из спеки §8, accessibility и локализация.

**Предусловия:** Stage 1 выполнен (тег `v0.1.0-stage1`), Xcode 26+, iOS 26+ симулятор.

**Рабочая директория:** `~/Developer/SleepDI`

**Architectural Changes from Stage 1:**
- UserDefaults → SwiftData (настройки, правки календарных событий, prep per-event)
- Добавление сервисов: `CalendarService` (EventKit), `HealthService` (HealthKit), `CalendarStore` (SwiftData)
- Добавление `TodayViewModel` расширяется для работы с реальными событиями календаря
- Обработка ошибок: ошибки HealthKit/EventKit → graceful degradation (спека §8)

---

## Task 0: Проверка окружения и зависимостей

**Files:** нет (только команды).

- [ ] **Step 1: Проверить что Stage 1 работает**

```bash
cd ~/Developer/SleepDI && swift test --package-path Packages/SleepKit 2>&1 | tail -3
```

Expected: `Test run with 12 tests passed`. Если нет — разобраться перед продолжением.

- [ ] **Step 2: Проверить entitlements для HealthKit и EventKit**

Для HealthKit и EventKit нужны entitlements. Добавим их в `project.yml` ( Task 1 ).

---

## Task 1: SwiftData модель и миграция с UserDefaults

**Files:**
- Modify: `Packages/SleepKit/Package.swift` (добавить SwiftData dependency)
- Modify: `project.yml` (добавить SwiftData framework, entitlements)
- Create: `Packages/SleepKit/Sources/SleepServices/DataModels.swift`
- Create: `Packages/SleepKit/Sources/SleepServices/DataStore.swift`
- Create: `Packages/SleepKit/Tests/SleepServicesTests/DataStoreTests.swift`
- Modify: `Packages/SleepKit/Sources/SleepServices/Stores.swift` (миграция)

**Context:** В Stage 1 настройки хранились в UserDefaults. SwiftData нужна для:
- Хранения правок/исключений событий календаря
- Prep time per event с запоминанием (кандидат №2 из ресёрча)
- Кэша персонального цикла
- Плана сдвига расписания

- [ ] **Step 1: Падающие тесты `DataStoreTests.swift`**

```swift
import Testing
import Foundation
import SwiftData
@testable import SleepServices

@MainActor
private func makeModelContext() -> ModelContext {
    let config = ModelConfiguration(isStoredInMemoryOnly: true)
    let container = try! ModelContainer(for: EventEdit.self, configurations: config)
    return container.mainContext
}

@Test func eventEditCRUD() async {
    let ctx = makeModelContext()
    let store = DataStore(context: ctx)

    // Создание
    let edit = store.upsertEventEdit(
        calendarEventIdentifier: "evt-123",
        title: "Рейс",
        prep: 90 * 60
    )
    #expect(store.eventEdit(for: "evt-123")?.prep == 90 * 60)
    #expect(edit.title == "Рейс")

    // Обновление
    store.upsertEventEdit(calendarEventIdentifier: "evt-123", title: "Рейс Москва", prep: nil)
    #expect(store.eventEdit(for: "evt-123")?.title == "Рейс Москва")
    #expect(store.eventEdit(for: "evt-123")?.prep == 90 * 60) // prep не изменился

    // Удаление
    store.deleteEventEdit(for: "evt-123")
    #expect(store.eventEdit(for: "evt-123") == nil)
}

@Test func settingsPersist() async {
    let ctx = makeModelContext()
    let store = DataStore(context: ctx)

    store.settings.targetSleep = 7.5 * 3600
    #expect(store.settings.targetSleep == 7.5 * 3600)
}
```

- [ ] **Step 2: Убедиться что падает** — ошибка компиляции `cannot find 'DataStore'`.

- [ ] **Step 3: Реализация `DataModels.swift`**

```swift
import Foundation
import SwiftData

@Model
public final class EventEdit {
    public var calendarEventIdentifier: String
    public var title: String
    public var prepOverride: TimeInterval?

    public init(calendarEventIdentifier: String, title: String, prepOverride: TimeInterval? = nil) {
        self.calendarEventIdentifier = calendarEventIdentifier
        self.title = title
        self.prepOverride = prepOverride
    }
}

@Model
public final class AppSettings {
    public var targetSleep: TimeInterval = 8 * 3600
    public var fallAsleepLatency: TimeInterval = 15 * 60
    public var cycleLength: TimeInterval = 90 * 60
    public var defaultPrep: TimeInterval = 60 * 60
    public var reminderLead: TimeInterval = 45 * 60
    public var calendarThresholdHour: Int = 12 // события до этого часа утра считаются

    public init() {}
}
```

`DataStore.swift`:

```swift
import Foundation
import SwiftData
import SleepCore

@MainActor
public final class DataStore {
    private let context: ModelContext

    public init(context: ModelContext) {
        self.context = context
    }

    public var settings: AppSettings {
        let descriptor = FetchDescriptor<AppSettings>()
        if let existing = try? context.fetch(descriptor).first {
            return existing
        }
        let settings = AppSettings()
        context.insert(settings)
        try? context.save()
        return settings
    }

    public func eventEdit(for calendarId: String) -> EventEdit? {
        let descriptor = FetchDescriptor<EventEdit>(
            predicate: #Predicate { $0.calendarEventIdentifier == calendarId }
        )
        return try? context.fetch(descriptor).first
    }

    public func upsertEventEdit(
        calendarEventIdentifier: String,
        title: String,
        prep: TimeInterval?
    ) -> EventEdit {
        if let existing = eventEdit(for: calendarEventIdentifier) {
            existing.title = title
            if let prep { existing.prepOverride = prep }
            try? context.save()
            return existing
        }
        let edit = EventEdit(
            calendarEventIdentifier: calendarEventIdentifier,
            title: title,
            prepOverride: prep
        )
        context.insert(edit)
        try? context.save()
        return edit
    }

    public func deleteEventEdit(for calendarId: String) {
        if let existing = eventEdit(for: calendarId) {
            context.delete(existing)
            try? context.save()
        }
    }

    public func toSleepGoal() -> SleepGoal {
        SleepGoal(
            targetSleep: settings.targetSleep,
            fallAsleepLatency: settings.fallAsleepLatency,
            cycleLength: settings.cycleLength,
            defaultPrep: settings.defaultPrep
        )
    }
}
```

- [ ] **Step 4: Тесты зелёные** — `swift test --package-path Packages/SleepKit` → all passed.

- [ ] **Step 5: Миграция UserDefaults → SwiftData в `Stores.swift`**

Удалить `SettingsStore` из `Stores.swift`. `TodayViewModel` теперь принимает `DataStore` вместо `UserDefaults`:

```swift
// TodayViewModel обновлённая сигнатура
public init(defaults: UserDefaults = .standard, now: @escaping @Sendable () -> Date = { Date() })
// →
public init(dataStore: DataStore, now: @escaping @Sendable () -> Date = { Date() })
```

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat(services): SwiftData models + DataStore + migration from UserDefaults"
```

---

## Task 2: CalendarService — EventKit чтение

**Files:**
- Create: `Packages/SleepKit/Sources/SleepServices/CalendarService.swift`
- Create: `Packages/SleepKit/Tests/SleepServicesTests/CalendarServiceTests.swift`

**Context:** Авто-детект первого утреннего события из EventKit (спека §3/§10-2). Только чтение. Фильтрация: until `calendarThresholdHour`, исключение all-day и отклонённых инвайтов.

- [ ] **Step 1: Падающие тесты `CalendarServiceTests.swift`**

```swift
import Testing
import Foundation
import EventKit
@testable import SleepServices

private actor CalendarSpy: CalendarServiceProtocol {
    var events: [EKEvent] = []
    func requestAccess() async -> Bool { true }
    func events(from start: Date, to end: Date) async -> [EKEvent] {
        events.filter { $0.startDate >= start && $0.startDate < end }
    }
    func startListening() async {}
    func stopListening() async {}
}

@Test func findsEarliestMorningEvent() async {
    let spy = CalendarSpy()
    let service = CalendarService(store: spy)

    let t0 = Date(timeIntervalSince1970: 1_750_000_000) // 2025-06-16 ~14:00 UTC
    let cal = Calendar.current

    // 3 события завтра: 08:00, 06:30, 10:00 — должно выбрать 06:30
    let event630 = EKEvent(eventStore: .init())
    event630.startDate = cal.date(bySettingHour: 6, minute: 30, second: 0, of: cal.date(byAdding: .day, value: 1, to: t0)!)!
    event630.isAllDay = false

    let event800 = EKEvent(eventStore: .init())
    event800.startDate = cal.date(bySettingHour: 8, minute: 0, second: 0, of: cal.date(byAdding: .day, value: 1, to: t0)!)!
    event800.isAllDay = false

    let event1000 = EKEvent(eventStore: .init())
    event1000.startDate = cal.date(bySettingHour: 10, minute: 0, second: 0, of: cal.date(byAdding: .day, value: 1, to: t0)!)!
    event1000.isAllDay = false

    spy.events = [event1000, event800, event630]

    let result = await service.nextMorningEvent(now: t0, thresholdHour: 12)
    #expect(result != nil)
    #expect(result!.startDate == event630.startDate)
}

@Test func ignoresAllDayEvents() async {
    let spy = CalendarSpy()
    let service = CalendarService(store: spy)

    let t0 = Date(timeIntervalSince1970: 1_750_000_000)
    let cal = Calendar.current

    let allDay = EKEvent(eventStore: .init())
    allDay.startDate = cal.date(byAdding: .day, value: 1, to: t0)!
    allDay.isAllDay = true

    let normal = EKEvent(eventStore: .init())
    normal.startDate = cal.date(bySettingHour: 9, minute: 0, second: 0, of: cal.date(byAdding: .day, value: 1, to: t0)!)!
    normal.isAllDay = false

    spy.events = [allDay, normal]

    let result = await service.nextMorningEvent(now: t0, thresholdHour: 12)
    #expect(result?.startDate == normal.startDate)
}

@Test func returnsNilWhenNoEvents() async {
    let spy = CalendarSpy()
    let service = CalendarService(store: spy)
    let t0 = Date(timeIntervalSince1970: 1_750_000_000)

    let result = await service.nextMorningEvent(now: t0, thresholdHour: 12)
    #expect(result == nil)
}
```

- [ ] **Step 2: Убедиться что падает** — `cannot find type 'CalendarServiceProtocol'`.

- [ ] **Step 3: Реализация `CalendarService.swift`**

```swift
import Foundation
import EventKit
import SleepCore

public protocol CalendarServiceProtocol: Sendable {
    func requestAccess() async -> Bool
    func events(from start: Date, to end: Date) async -> [EKEvent]
    func startListening() async
    func stopListening() async
}

public final class CalendarService: CalendarServiceProtocol, @unchecked Sendable {
    private let store: EKEventStore
    private var streamTask: Task<Void, Never>?

    public init(store: EKEventStore = .init()) {
        self.store = store
    }

    public func requestAccess() async -> Bool {
        if #available(iOS 17, *) {
            return await withCheckedContinuation { continuation in
                store.requestFullAccessToEvents { granted, _ in
                    continuation.resume(returning: granted)
                }
            }
        } else {
            return await withCheckedContinuation { continuation in
                store.requestAccess(to: .event) { granted, _ in
                    continuation.resume(returning: granted)
                }
            }
        }
    }

    public func events(from start: Date, to end: Date) async -> [EKEvent] {
        let predicate = store.predicateForEvents(withStart: start, end: end, calendars: nil)
        return store.events(matching: predicate)
    }

    public func nextMorningEvent(now: Date, thresholdHour: Int) async -> EKEvent? {
        let cal = Calendar.current
        guard let tomorrow = cal.date(byAdding: .day, value: 1, to: now),
              let endOfDay = cal.date(bySettingHour: thresholdHour, minute: 0, second: 0, of: tomorrow)
        else { return nil }

        let allEvents = await events(from: tomorrow, to: endOfDay)
        let filtered = allEvents
            .filter { !$0.isAllDay }
            .filter { $0.startDate > now }
            .sorted { $0.startDate < $1.startDate }

        return filtered.first
    }

    public func startListening() async {
        streamTask = Task { [weak self] in
            for await _ in NotificationCenter.default.notifications(named: .EKEventStoreChanged) {
                // ViewModels подписываются на это уведомление через NotificationCenter
            }
        }
    }

    public func stopListening() async {
        streamTask?.cancel()
        streamTask = nil
    }
}
```

- [ ] **Step 4: Тесты зелёные** — `swift test --package-path Packages/SleepKit` → all passed.

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(services): CalendarService with EventKit auto-detect"
```

---

## Task 3: HealthService — HealthKit чтение

**Files:**
- Create: `Packages/SleepKit/Sources/SleepServices/HealthService.swift`
- Create: `Packages/SleepKit/Tests/SleepServicesTests/HealthServiceTests.swift`

**Context:** Чтение стадий сна из HealthKit для:
- Персональной длины цикла (по стадиям за ~30 дней, спека §3)
- Фактического сна за ночь (для sleep debt в Stage 4)
- Времени засыпания (для latency)

- [ ] **Step 1: Падающие тесты `HealthServiceTests.swift`**

```swift
import Testing
import Foundation
import HealthKit
@testable import SleepServices

private actor HealthSpy: HealthServiceProtocol {
    var sleepSamples: [HKCategorySample] = []
    var authorized = true

    func requestAuthorization(types: Set<HKSampleType>) async -> Bool { authorized }
    func sleepSamples(from start: Date, to end: Date) async -> [HKCategorySample] {
        sleepSamples.filter { $0.startDate >= start && $0.endDate <= end }
    }
}

@Test func calculatesPersonalCycleLength() async {
    let spy = HealthSpy()
    let service = HealthService(store: HKHealthStore(), protocol: spy)

    // Симулируем 5 ночей с циклами ~95 мин
    let base = Date(timeIntervalSince1970: 1_750_000_000)
    let cal = Calendar.current

    for dayOffset in 0..<5 {
        let nightStart = cal.date(byAdding: .day, value: dayOffset, to: base)!
        // 5 циклов по ~95 мин = 475 мин сна
        let sleepEnd = nightStart.addingTimeInterval(475 * 60)

        let sample = HKCategorySample(
            type: HKCategoryType.categoryType(forIdentifier: .sleepAnalysis)!,
            value: HKCategoryValueSleepAnalysis.asleepCore.rawValue,
            start: nightStart,
            end: sleepEnd
        )
        spy.sleepSamples.append(sample)
    }

    let cycle = await service.personalCycleLength()
    #expect(cycle != nil)
    // 475 мин / 5 циклов = ~95 мин → допустим диапазон 80–100 мин
    #expect(cycle! >= 80 * 60 && cycle! <= 100 * 60)
}

@Test func returnsNilWithNoData() async {
    let spy = HealthSpy()
    let service = HealthService(store: HKHealthStore(), protocol: spy)

    let cycle = await service.personalCycleLength()
    #expect(cycle == nil)
}
```

- [ ] **Step 2: Убедиться что падает** — `cannot find type 'HealthServiceProtocol'`.

- [ ] **Step 3: Реализация `HealthService.swift`**

```swift
import Foundation
import HealthKit
import SleepCore

public protocol HealthServiceProtocol: Sendable {
    func requestAuthorization(types: Set<HKSampleType>) async -> Bool
    func sleepSamples(from start: Date, to end: Date) async -> [HKCategorySample]
}

public final class HealthService: @unchecked Sendable {
    private let store: HKHealthStore
    private let protocolImpl: any HealthServiceProtocol

    public init(store: HKHealthStore = HKHealthStore(), protocol protocolImpl: any HealthServiceProtocol? = nil) {
        self.store = store
        self.protocolImpl = protocolImpl ?? LiveHealthService(store: store)
    }

    public func requestAuthorization() async -> Bool {
        let types: Set<HKSampleType> = [
            HKCategoryType.categoryType(forIdentifier: .sleepAnalysis)!
        ]
        return await protocolImpl.requestAuthorization(types: types)
    }

    public func personalCycleLength() async -> TimeInterval? {
        let cal = Calendar.current
        let now = Date()
        guard let thirtyDaysAgo = cal.date(byAdding: .day, value: -30, to: now) else { return nil }

        let samples = await protocolImpl.sleepSamples(from: thirtyDaysAgo, to: now)
        let asleepSamples = samples.filter { sample in
            let value = HKCategoryValueSleepAnalysis(rawValue: sample.value)
            return value == .asleepCore || value == .asleepDeep || value == .asleepREM
        }

        guard asleepSamples.count >= 5 else { return nil }

        // Оценка: сортируем по дате, группируем по ночам
        let sorted = asleepSamples.sorted { $0.startDate < $1.startDate }
        var nightDurations: [TimeInterval] = []
        var currentNightStart: Date?
        var currentNightEnd: Date?

        for sample in sorted {
            if let lastEnd = currentNightEnd,
               sample.startDate.timeIntervalSince(lastEnd) < 4 * 3600 {
                currentNightEnd = max(currentNightEnd ?? .distantPast, sample.endDate)
            } else {
                if let start = currentNightStart, let end = currentNightEnd {
                    nightDurations.append(end.timeIntervalSince(start))
                }
                currentNightStart = sample.startDate
                currentNightEnd = sample.endDate
            }
        }
        if let start = currentNightStart, let end = currentNightEnd {
            nightDurations.append(end.timeIntervalSince(start))
        }

        // Грубая оценка: делим на типичное кол-во циклов (4-6)
        let avgNight = nightDurations.reduce(0, +) / Double(nightDurations.count)
        let typicalCycles = 5.0
        let estimated = avgNight / typicalCycles

        // Приёмлемый диапазон: 70–120 мин
        guard estimated >= 70 * 60 && estimated <= 120 * 60 else { return nil }
        return estimated
    }

    public func lastNightSleep(now: Date) async -> TimeInterval? {
        let cal = Calendar.current
        guard let yesterday = cal.date(byAdding: .day, value: -1, to: now),
              let startOfDay = cal.date(bySettingHour: 18, minute: 0, second: 0, of: yesterday)
        else { return nil }

        let samples = await protocolImpl.sleepSamples(from: startOfDay, to: now)
        let asleepSamples = samples.filter { sample in
            let value = HKCategoryValueSleepAnalysis(rawValue: sample.value)
            return value == .asleepCore || value == .asleepDeep || value == .asleepREM
        }

        guard let earliest = asleepSamples.map({ $0.startDate }).min(),
              let latest = asleepSamples.map({ $0.endDate }).max()
        else { return nil }

        return latest.timeIntervalSince(earliest)
    }
}

private final class LiveHealthService: HealthServiceProtocol, @unchecked Sendable {
    private let store: HKHealthStore

    init(store: HKHealthStore) { self.store = store }

    func requestAuthorization(types: Set<HKSampleType>) async -> Bool {
        await withCheckedContinuation { continuation in
            store.requestAuthorization(toShare: [], read: types) { granted, _ in
                continuation.resume(returning: granted)
            }
        }
    }

    func sleepSamples(from start: Date, to end: Date) async -> [HKCategorySample] {
        await withCheckedContinuation { continuation in
            let type = HKCategoryType.categoryType(forIdentifier: .sleepAnalysis)!
            let predicate = HKQuery.predicateForSamples(withStart: start, end: end)
            let query = HKSampleQuery(sampleType: type, predicate: predicate, limit: HKObjectQueryNoLimit) { _, samples, _ in
                continuation.resume(returning: samples as? [HKCategorySample] ?? [])
            }
            store.execute(query)
        }
    }
}
```

- [ ] **Step 4: Тесты зелёные** — `swift test --package-path Packages/SleepKit` → all passed.

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(services): HealthService with cycle estimation + last night sleep"
```

---

## Task 4: Расширение SleepCore — SleepGoal из HealthKit

**Files:**
- Modify: `Packages/SleepKit/Sources/SleepCore/Model.swift`
- Modify: `Packages/SleepKit/Sources/SleepCore/SleepPlanner.swift`
- Modify: `Packages/SleepKit/Tests/SleepCoreTests/SleepPlannerTests.swift`

**Context:** Обновить `SleepGoal` чтобы принимать персональный цикл и latency из HealthKit. Сделать `cycleLength` optional с fallback на default.

- [ ] **Step 1: Тесты** — текущие тесты должны пройти без изменений (дефолты не меняются).

- [ ] **Step 2: Добавить в `Model.swift` convenience init:**

```swift
extension SleepGoal {
    public init(
        personalCycleLength: TimeInterval? = nil,
        personalLatency: TimeInterval? = nil
    ) {
        self.init(
            targetSleep: 8 * 3600,
            fallAsleepLatency: personalLatency ?? 15 * 60,
            cycleLength: personalCycleLength ?? 90 * 60,
            defaultPrep: 60 * 60
        )
    }
}
```

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat(core): SleepGoal accepts personal cycle/latency from HealthKit"
```

---

## Task 5: Обновление TodayViewModel — интеграция EventKit + HealthKit

**Files:**
- Modify: `Packages/SleepKit/Sources/SleepServices/TodayViewModel.swift`
- Modify: `Packages/SleepKit/Tests/SleepServicesTests/TodayViewModelTests.swift`

**Context:** `TodayViewModel` теперь:
1. Автоматически ищет утреннее событие через `CalendarService`
2. Подтягивает персональный цикл через `HealthService`
3. Позволяет исключить/восстановить событие календаря
4. Сохраняет prep per-event через `DataStore`

- [ ] **Step 1: Обновлённые тесты**

```swift
// Добавить в TodayViewModelTests.swift

@MainActor @Test func autoDetectEventFromCalendar() async {
    let defaults = UserDefaults(suiteName: "sleepdi-tests2")!
    defaults.removePersistentDomain(forName: "sleepdi-tests2")

    // Мок calendar service
    let calSpy = CalendarSpy()
    // calSpy настроен с событием завтра в 08:00

    let vm = TodayViewModel(defaults: defaults, calendarService: calSpy, now: { t0 })

    // VM должен автоматически подхватить событие
    // (после async инициализации)
    // Это требует async init или start() метода
}
```

- [ ] **Step 2: Реализация обновлённого `TodayViewModel`**

```swift
@MainActor @Observable
public final class TodayViewModel {
    public private(set) var plan: SleepPlan?
    public var goal: SleepGoal {
        didSet { refresh() }
    }
    public var deadline: Deadline?
    public var calendarEvent: CalendarEventInfo?
    public var healthAuthorized = false

    private let dataStore: DataStore
    private let calendarService: (any CalendarServiceProtocol)?
    private let healthService: HealthService?
    private let now: @Sendable () -> Date

    public struct CalendarEventInfo {
        public let eventIdentifier: String
        public let title: String
        public let startDate: Date
        public let prep: TimeInterval
    }

    public init(
        dataStore: DataStore,
        calendarService: (any CalendarServiceProtocol)? = nil,
        healthService: HealthService? = nil,
        now: @escaping @Sendable () -> Date = { Date() }
    ) {
        self.dataStore = dataStore
        self.calendarService = calendarService
        self.healthService = healthService
        self.now = now
        self.goal = dataStore.toSleepGoal()
        refresh()
    }

    public func start() async {
        // HealthKit: подтянуть персональный цикл
        if let healthService {
            healthAuthorized = await healthService.requestAuthorization()
            if healthAuthorized, let cycle = await healthService.personalCycleLength() {
                goal.cycleLength = cycle
                dataStore.settings.cycleLength = cycle
            }
        }

        // EventKit: авто-детект утреннего события
        await detectMorningEvent()
    }

    public func detectMorningEvent() async {
        guard let calendarService else { return }

        let cal = Calendar.current
        guard let tomorrow = cal.date(byAdding: .day, value: 1, to: now()) else { return }
        guard let threshold = cal.date(
            bySettingHour: dataStore.settings.calendarThresholdHour,
            minute: 0, second: 0, of: tomorrow
        ) else { return }

        if let event = await calendarService.nextMorningEvent(
            now: now(),
            thresholdHour: dataStore.settings.calendarThresholdHour
        ) {
            let storedPrep = dataStore.eventEdit(for: event.eventIdentifier)?.prepOverride
            let prep = storedPrep ?? dataStore.settings.defaultPrep

            calendarEvent = CalendarEventInfo(
                eventIdentifier: event.eventIdentifier,
                title: event.title,
                startDate: event.startDate,
                prep: prep
            )
            deadline = Deadline(
                title: event.title,
                eventStart: event.startDate,
                prep: prep
            )
        }
    }

    public func excludeEvent() {
        calendarEvent = nil
        deadline = nil
    }

    public func setManualDeadline(_ deadline: Deadline) {
        calendarEvent = nil
        self.deadline = deadline
    }

    public func refresh() {
        guard let deadline else { plan = nil; return }
        plan = SleepPlanner.plan(now: now(), deadline: deadline, goal: goal)
    }
}
```

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat(services): TodayViewModel with EventKit auto-detect + HealthKit cycle"
```

---

## Task 6: Обработка ошибок и пустых состояний (спека §8)

**Files:**
- Modify: `SleepDI/Features/Today/TodayView.swift`
- Create: `SleepDI/Features/Today/HealthPermissionBanner.swift`

**Context:** Спека §8 описывает поведение при отсутствии доступа к Health/календарю. Сейчас молчаливо игнорируем.

- [ ] **Step 1: Баннер при отказе от уведомлений**

```swift
// HealthPermissionBanner.swift
import SwiftUI

struct HealthPermissionBanner: View {
    let onRetry: () -> Void

    var body: some View {
        GlassCard {
            VStack(spacing: 8) {
                Label("Нет доступа к данным сна", systemImage: "heart.slash")
                    .font(.footnote.bold())
                    .foregroundStyle(Palette.accentEvent)
                Text("Приложение работает в оценочном режиме (цикл 90 мин). Дайте доступ в Настройках для точных расчётов.")
                    .font(.caption)
                    .foregroundStyle(Palette.textSecondary)
                Button("Открыть Настройки") { onRetry() }
                    .font(.caption.bold())
            }
        }
    }
}
```

- [ ] **Step 2: Интегрировать в `TodayView`**

Добавить条件ный показ `HealthPermissionBanner` когда `viewModel.healthAuthorized == false`.

- [ ] **Step 3: Commit**

```bash
git add -A && git commit -m "feat(ui): health permission banner + graceful degradation"
```

---

## Task 7: Логирование (код-ревью §3)

**Files:**
- Modify: `Packages/SleepKit/Sources/SleepServices/TodayViewModel.swift`
- Modify: `Packages/SleepKit/Sources/SleepServices/CalendarService.swift`
- Modify: `SleepDI/Services/UNReminderScheduler.swift`

**Context:** Код-ревью Stage 1 (§3): молчаливые `try?` при сериализации и в `UNReminderScheduler`. Ввести `os.Logger`.

- [ ] **Step 1: Добавить логгеры**

```swift
import os

private let logger = Logger(subsystem: "com.shalm.sleepdi", category: "TodayViewModel")
```

Заменить `try?` на `try? ... { logger.error("...") }` в:
- `DataStore` (сериализация SwiftData)
- `UNReminderScheduler` (добавление уведомления)
- `TodayViewModel` (обнаружение события)

- [ ] **Step 2: Commit**

```bash
git add -A && git commit -m "feat: add os.Logger for serialization and notification errors"
```

---

## Task 8: Accessibility (код-ревью §5)

**Files:**
- Modify: `SleepDI/DesignSystem/HeroCountdownView.swift`
- Modify: `SleepDI/DesignSystem/NightTimelineView.swift`
- Modify: `SleepDI/Features/Today/TodayView.swift`

**Context:** Код-ревью Stage 1 (§5): добавить `accessibilityLabel/Value` в ключевые элементы.

- [ ] **Step 1: Добавить accessibility в `HeroCountdownView`**

```swift
.accessibilityElement(children: .combine)
.accessibilityLabel("Сна осталось \(Self.duration(plan.sleepAvailableNow))")
.accessibilityValue(plan.isShortNight
    ? "Меньше цели, \(plan.cyclesAvailableNow) циклов"
    : "Хватает на \(plan.cyclesAvailableNow) циклов")
```

- [ ] **Step 2: Добавить accessibility в `NightTimelineView`**

```swift
.accessibilityElement(children: .ignore)
.accessibilityLabel("Лента ночи: отбой \(time(effectiveBedtime)), \(plan.alarmCycles) циклов, будильник \(time(plan.alarmTime))")
```

- [ ] **Step 3: Добавить accessibilityLabel на кнопки TodayView**

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat(a11y): accessibility labels for hero, timeline, and buttons"
```

---

## Task 9: Локализация (код-ревью §8)

**Files:**
- Create: `SleepDI/Resources/Localizable.xcstrings`
- Modify: все файлы с захардкоженными строками

**Context:** Код-ревью Stage 1 (§8): все строки захардкожены по-русски. Перенести в `String(localized:)` + каталог. Триггер — публичный релиз (спека §1).

- [ ] **Step 1: Создать `Localizable.xcstrings` с русским языком**

Экспортировать все строки из:
- `TodayView` (空 состояния, заголовки)
- `HeroCountdownView` (формулы)
- `NightTimelineView` (лейблы)
- `EventEditorSheet` (поля формы)
- `HealthPermissionBanner`

- [ ] **Step 2: Заменить литералы на `String(localized:)`**

```swift
// Было:
Text("К чему готовимся завтра?")
// Стало:
Text(LocalizedStringKey("today_empty_title"))
```

- [ ] **Step 3: Добавить английский перевод (для TestFlight)**

- [ ] **Step 4: Commit**

```bash
git add -A && git commit -m "feat(i18n): localization catalog with Russian + English"
```

---

## Task 10: Обновление UI — экран «Сегодня» с реальными данными

**Files:**
- Modify: `SleepDI/Features/Today/TodayView.swift`
- Modify: `SleepDI/Features/Today/EventEditorSheet.swift`
- Modify: `SleepDI/SleepDIApp.swift`

**Context:** TodayView теперь показывает:
- Авто-обнаруженное событие из календаря
- Кнопку «Исключить событие» для календарных
- Ручной ввод для ручных событий
- HealthKit-статус
- Всё вместе

- [ ] **Step 1: Обновить `TodayView`**

Добавить:
- Карточка календарного события с кнопкой «Исключить»
- Fallback на ручной ввод если календарь недоступен
- HealthPermissionBanner
- Вызов `viewModel.start()` в `.task`

- [ ] **Step 2: Обновить `EventEditorSheet`**

Добавить переключатель «Использовать календарь» / «Ввести вручную».

- [ ] **Step 3: Обновить `SleepDIApp.swift`**

Настроить SwiftData container в Environment:
```swift
@main
struct SleepDIApp: App {
    var body: some Scene {
        WindowGroup {
            TodayView()
        }
        .modelContainer(for: [EventEdit.self, AppSettings.self])
    }
}
```

- [ ] **Step 4: Сборка + запуск в симуляторе**

```bash
xcodegen generate
xcodebuild -project SleepDI.xcodeproj -scheme SleepDI \
  -destination "platform=iOS Simulator,name=iPhone 17 Pro" -quiet build
```

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(app): Today screen with calendar integration + HealthKit permissions"
```

---

## Task 11: Финал Stage 2

**Files:**
- Modify: `README.md`
- Modify: `_index.md`

- [ ] **Step 1: Полный прогон тестов**

```bash
swift test --package-path Packages/SleepKit 2>&1 | tail -5
xcodebuild -project SleepDI.xcodeproj -scheme SleepDI \
  -destination "platform=iOS Simulator,name=iPhone 17 Pro" -quiet build
```

Expected: все тесты зелёные, BUILD SUCCEEDED.

- [ ] **Step 2: Обновить README.md**

Добавить раздел «Stage 2»: EventKit/HealthKit, SwiftData, accessibility, локализация.

- [ ] **Step 3: Обновить `_index.md`**

Обновить текущий статус и следующий шаг (Stage 3: AlarmKit).

- [ ] **Step 4: Tag + commit**

```bash
git add -A && git commit -m "chore: Stage 2 complete" && git tag v0.2.0-stage2
```

- [ ] **Step 5: Отчёт** — что сделано, что нового, что проверить вручную (доступ к Health/календарю на реальном устройстве).

---

## Self-review

- **Покрытие Stage 2 спеки:**
  - EventKit авто-детект §3/§10-2 → Task 2, 5, 10
  - HealthKit чтение (стадии, цикл, latency) §3 → Task 3, 4, 5
  - Лента ночи на реальных данных §4/§10-2 → Task 5, 10
  - Prep time per event §3 → Task 1, 5
  - SwiftData §5 → Task 1
  - Ошибки/пустые состояния §8 → Task 6
  - Логирование (ревью §3) → Task 7
  - Accessibility (ревью §5) → Task 8
  - Локализация (ревью §8) → Task 9
- **Что НЕ в Stage 2:** AlarmKit (Stage 3), sleep debt (Stage 4), wind-down/звуки (Stage 5), виджеты (Stage 6).
- **Консистентность:** `CalendarServiceProtocol` и `HealthServiceProtocol` следуют паттерну `ReminderScheduling` из Stage 1 (DI через протоколы).
