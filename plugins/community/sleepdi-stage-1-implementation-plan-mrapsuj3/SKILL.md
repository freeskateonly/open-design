# SleepDI Stage 1 «Каркас» — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking. Если superpowers не установлен — выполняй задачи строго по порядку, отмечая чекбоксы и коммитя после каждого шага «Commit».

**Goal:** Рабочее iOS-приложение на iPhone-симуляторе: экран «Сегодня» показывает «сколько сна получишь, если ляжешь сейчас» относительно вручную введённого события, ленту ночи с циклами и ставит вечернее уведомление «пора укладываться».

**Architecture:** Пакет SPM `SleepKit` с двумя таргетами — `SleepCore` (чистая расчётная модель, TDD через `swift test`) и `SleepServices` (view-модель, сторы, планировщик напоминаний — тоже headless-тестируемые). Поверх — тонкое SwiftUI-приложение `SleepDI`, проект генерируется XcodeGen из `project.yml` (никогда не редактируем .xcodeproj руками). Спека: `PROJECTS/SLEEPDI/specs/2026-06-11-sleep-app-design.md` (на Mac: `~/brain/PROJECTS/SLEEPDI/specs/`).

**Tech Stack:** Swift 6, SwiftUI, Swift Testing (`import Testing`), Observation (@Observable), UserNotifications, XcodeGen, iOS 26 SDK (Xcode 26).

**Отступление от спеки (осознанное, YAGNI):** настройки и ручное событие в Stage 1 храним в UserDefaults (Codable JSON), а не SwiftData — SwiftData введём в Stage 2, когда появятся правки календарных событий. EventKit/HealthKit/AlarmKit — Stage 2/3, в этом плане их НЕТ.

**Рабочая директория на Mac:** `~/Developer/SleepDI` (создаётся в Task 1). Bundle id: `com.shalm.sleepdi` (поменять в `project.yml`, если нужно).

---

### Task 0: Проверка окружения

**Files:** нет (только команды).

- [ ] **Step 1: Проверить Xcode 26**

Run: `xcodebuild -version`
Expected: `Xcode 26.x`. Если меньше — остановись и сообщи пользователю: нужен Xcode 26 (iOS 26 SDK, AlarmKit в Stage 3).

- [ ] **Step 2: Поставить XcodeGen**

Run: `which xcodegen || brew install xcodegen`
Expected: путь к xcodegen (например `/opt/homebrew/bin/xcodegen`).

- [ ] **Step 3: Найти iOS 26 симулятор**

Run: `xcrun simctl list devices available | grep -i iphone | head -5`
Expected: хотя бы один iPhone. Запомни точное имя (например `iPhone 17 Pro`) — подставляй его во все `-destination` ниже вместо `iPhone 17 Pro`.

### Task 1: Репозиторий и скелет проекта

**Files:**
- Create: `~/Developer/SleepDI/.gitignore`
- Create: `~/Developer/SleepDI/project.yml`
- Create: `~/Developer/SleepDI/SleepDI/SleepDIApp.swift`
- Create: `~/Developer/SleepDI/Packages/SleepKit/Package.swift`

- [ ] **Step 1: Создать репозиторий**

```bash
mkdir -p ~/Developer/SleepDI && cd ~/Developer/SleepDI && git init -b main
```

- [ ] **Step 2: .gitignore**

```gitignore
.DS_Store
xcuserdata/
*.xcodeproj
.build/
DerivedData/
```

(`*.xcodeproj` игнорируем сознательно: проект — артефакт XcodeGen.)

- [ ] **Step 3: project.yml**

```yaml
name: SleepDI
options:
  bundleIdPrefix: com.shalm
  deploymentTarget:
    iOS: "26.0"
packages:
  SleepKit:
    path: Packages/SleepKit
targets:
  SleepDI:
    type: application
    platform: iOS
    sources: [SleepDI]
    dependencies:
      - package: SleepKit
        product: SleepCore
      - package: SleepKit
        product: SleepServices
    settings:
      base:
        SWIFT_VERSION: "6.0"
        INFOPLIST_KEY_UILaunchScreen_Generation: YES
        INFOPLIST_KEY_UIUserInterfaceStyle: Dark
```

- [ ] **Step 4: Минимальный app entry `SleepDI/SleepDIApp.swift`**

```swift
import SwiftUI

@main
struct SleepDIApp: App {
    var body: some Scene {
        WindowGroup {
            Text("SleepDI")
                .preferredColorScheme(.dark)
        }
    }
}
```

- [ ] **Step 5: Скелет пакета (нужен, иначе xcodegen упадёт на packages)**

```bash
mkdir -p Packages/SleepKit/Sources/SleepCore Packages/SleepKit/Sources/SleepServices \
         Packages/SleepKit/Tests/SleepCoreTests Packages/SleepKit/Tests/SleepServicesTests
```

Create `Packages/SleepKit/Package.swift`:

```swift
// swift-tools-version: 6.0
import PackageDescription

let package = Package(
    name: "SleepKit",
    platforms: [.iOS(.v26), .macOS(.v15)], // если .v26 не компилится: .iOS("26.0")
    products: [
        .library(name: "SleepCore", targets: ["SleepCore"]),
        .library(name: "SleepServices", targets: ["SleepServices"]),
    ],
    targets: [
        .target(name: "SleepCore"),
        .target(name: "SleepServices", dependencies: ["SleepCore"]),
        .testTarget(name: "SleepCoreTests", dependencies: ["SleepCore"]),
        .testTarget(name: "SleepServicesTests", dependencies: ["SleepServices"]),
    ]
)
```

Создай placeholder-файлы, чтобы таргеты были непустыми:

- `Packages/SleepKit/Sources/SleepCore/SleepCore.swift` → `// SleepCore`
- `Packages/SleepKit/Sources/SleepServices/SleepServices.swift` → `// SleepServices`
- `Packages/SleepKit/Tests/SleepCoreTests/Placeholder.swift` → `// tests`
- `Packages/SleepKit/Tests/SleepServicesTests/Placeholder.swift` → `// tests`

- [ ] **Step 6: Сгенерировать проект и собрать**

```bash
xcodegen generate
xcodebuild -project SleepDI.xcodeproj -scheme SleepDI \
  -destination "platform=iOS Simulator,name=iPhone 17 Pro" -quiet build
```

Expected: `** BUILD SUCCEEDED **`. Если симулятор не найден — подставь имя из Task 0 Step 3.

- [ ] **Step 7: Commit**

```bash
git add -A && git commit -m "chore: project skeleton (XcodeGen + SleepKit package)"
```

### Task 2: SleepCore — типы и крайнее время отбоя

**Files:**
- Create: `Packages/SleepKit/Sources/SleepCore/Model.swift`
- Create: `Packages/SleepKit/Sources/SleepCore/SleepPlanner.swift`
- Create: `Packages/SleepKit/Tests/SleepCoreTests/SleepPlannerTests.swift`
- Delete: `Packages/SleepKit/Tests/SleepCoreTests/Placeholder.swift`

Формулы (спека §3): `wakeDeadline = событие − prep`; `latestBedtime = wakeDeadline − targetSleep − latency`.

- [ ] **Step 1: Написать падающий тест `SleepPlannerTests.swift`**

```swift
import Testing
import Foundation
@testable import SleepCore

let t0 = Date(timeIntervalSince1970: 1_750_000_000)
func hours(_ h: Double) -> TimeInterval { h * 3600 }
func minutes(_ m: Double) -> TimeInterval { m * 60 }

@Test func latestBedtimeLeavesRoomForSleepPrepAndLatency() {
    // дефолты: сон 8ч, засыпание 15м, цикл 90м, сборы 60м
    let goal = SleepGoal()
    let deadline = Deadline(title: "Рейс", eventStart: t0.addingTimeInterval(hours(10)))
    let plan = SleepPlanner.plan(now: t0, deadline: deadline, goal: goal)
    #expect(plan?.wakeDeadline == t0.addingTimeInterval(hours(9)))        // событие − 1ч сборов
    #expect(plan?.latestBedtime == t0.addingTimeInterval(minutes(45)))    // − 8ч сна − 15м засыпания
}

@Test func explicitPrepOverridesDefault() {
    let goal = SleepGoal()
    let deadline = Deadline(title: "Звонок", eventStart: t0.addingTimeInterval(hours(10)), prep: minutes(30))
    let plan = SleepPlanner.plan(now: t0, deadline: deadline, goal: goal)
    #expect(plan?.wakeDeadline == t0.addingTimeInterval(hours(9.5)))
}
```

- [ ] **Step 2: Убедиться, что тест падает**

Run: `swift test --package-path Packages/SleepKit 2>&1 | tail -5`
Expected: ошибка компиляции `cannot find 'SleepGoal' in scope`.

- [ ] **Step 3: Реализация. `Model.swift`:**

```swift
import Foundation

public struct SleepGoal: Sendable, Equatable, Codable {
    public var targetSleep: TimeInterval
    public var fallAsleepLatency: TimeInterval
    public var cycleLength: TimeInterval
    public var defaultPrep: TimeInterval

    public init(
        targetSleep: TimeInterval = 8 * 3600,
        fallAsleepLatency: TimeInterval = 15 * 60,
        cycleLength: TimeInterval = 90 * 60,
        defaultPrep: TimeInterval = 60 * 60
    ) {
        self.targetSleep = targetSleep
        self.fallAsleepLatency = fallAsleepLatency
        self.cycleLength = cycleLength
        self.defaultPrep = defaultPrep
    }
}

public struct Deadline: Sendable, Equatable, Codable {
    public var title: String
    public var eventStart: Date
    /// nil → используется SleepGoal.defaultPrep
    public var prep: TimeInterval?

    public init(title: String, eventStart: Date, prep: TimeInterval? = nil) {
        self.title = title
        self.eventStart = eventStart
        self.prep = prep
    }
}

public struct SleepPlan: Sendable, Equatable {
    public var wakeDeadline: Date
    public var latestBedtime: Date
}
```

`SleepPlanner.swift`:

```swift
import Foundation

public enum SleepPlanner {
    public static func plan(now: Date, deadline: Deadline, goal: SleepGoal) -> SleepPlan? {
        let prep = deadline.prep ?? goal.defaultPrep
        let wakeDeadline = deadline.eventStart.addingTimeInterval(-prep)
        let latestBedtime = wakeDeadline.addingTimeInterval(-(goal.targetSleep + goal.fallAsleepLatency))
        return SleepPlan(wakeDeadline: wakeDeadline, latestBedtime: latestBedtime)
    }
}
```

Удали `Tests/SleepCoreTests/Placeholder.swift`; файл `Sources/SleepCore/SleepCore.swift` можно удалить.

- [ ] **Step 4: Тесты зелёные**

Run: `swift test --package-path Packages/SleepKit 2>&1 | tail -3`
Expected: `Test run with N tests passed` (0 failures).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(core): SleepGoal/Deadline/SleepPlan + latest bedtime"
```

### Task 3: SleepCore — «сна осталось сейчас», циклы и время будильника

**Files:**
- Modify: `Packages/SleepKit/Sources/SleepCore/Model.swift`
- Modify: `Packages/SleepKit/Sources/SleepCore/SleepPlanner.swift`
- Modify: `Packages/SleepKit/Tests/SleepCoreTests/SleepPlannerTests.swift`

Формулы: `sleepAvailableNow = max(0, wakeDeadline − now − latency)`; будильник от `effectiveBedtime = max(now, latestBedtime)`: `alarmCycles = floor((wakeDeadline − effectiveBedtime − latency)/cycle)`, `alarmTime = effectiveBedtime + latency + alarmCycles × cycle`; если циклов 0 — будильник на `wakeDeadline`.

- [ ] **Step 1: Добавить падающие тесты (в конец `SleepPlannerTests.swift`)**

```swift
@Test func sleepAvailableNowAndCycles() {
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Рейс", eventStart: t0.addingTimeInterval(hours(10))),
        goal: SleepGoal()
    )
    #expect(plan?.sleepAvailableNow == hours(8.75))   // 9ч − 15м засыпания
    #expect(plan?.cyclesAvailableNow == 5)            // floor(8.75 / 1.5)
    #expect(plan?.isShortNight == false)
}

@Test func alarmRingsAtEndOfLastFullCycle() {
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Рейс", eventStart: t0.addingTimeInterval(hours(10))),
        goal: SleepGoal()
    )
    // отбой t0+45м, засыпание 15м, 5 циклов × 90м = 7.5ч → t0 + 8.5ч (за 30м до wakeDeadline)
    #expect(plan?.alarmCycles == 5)
    #expect(plan?.alarmTime == t0.addingTimeInterval(hours(8.5)))
}

@Test func shortNightStillGivesAlarmOnCycleBoundary() {
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Ранний подъём", eventStart: t0.addingTimeInterval(hours(5))),
        goal: SleepGoal()
    )
    // wakeDeadline t0+4ч; latestBedtime в прошлом → отбой = now
    #expect(plan?.isShortNight == true)
    #expect(plan?.sleepAvailableNow == hours(3.75))
    #expect(plan?.alarmCycles == 2)
    #expect(plan?.alarmTime == t0.addingTimeInterval(minutes(15) + hours(3))) // 15м + 2×90м
}

@Test func zeroCyclesFallsBackToWakeDeadline() {
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Совсем скоро", eventStart: t0.addingTimeInterval(hours(2))),
        goal: SleepGoal()
    )
    // wakeDeadline t0+1ч; max сон 45м < цикла
    #expect(plan?.alarmCycles == 0)
    #expect(plan?.alarmTime == t0.addingTimeInterval(hours(1)))
}
```

- [ ] **Step 2: Убедиться, что падают**

Run: `swift test --package-path Packages/SleepKit 2>&1 | tail -5`
Expected: ошибка компиляции `value of type 'SleepPlan' has no member 'sleepAvailableNow'`.

- [ ] **Step 3: Реализация. `SleepPlan` в `Model.swift` целиком заменить на:**

```swift
public struct SleepPlan: Sendable, Equatable {
    public var wakeDeadline: Date
    public var latestBedtime: Date
    public var sleepAvailableNow: TimeInterval
    public var cyclesAvailableNow: Int
    public var alarmTime: Date
    public var alarmCycles: Int
    public var isShortNight: Bool
}
```

`SleepPlanner.plan` целиком заменить на:

```swift
public static func plan(now: Date, deadline: Deadline, goal: SleepGoal) -> SleepPlan? {
    let prep = deadline.prep ?? goal.defaultPrep
    let wakeDeadline = deadline.eventStart.addingTimeInterval(-prep)
    let latestBedtime = wakeDeadline.addingTimeInterval(-(goal.targetSleep + goal.fallAsleepLatency))

    let sleepAvailableNow = max(0, wakeDeadline.timeIntervalSince(now) - goal.fallAsleepLatency)
    let cyclesAvailableNow = Int(sleepAvailableNow / goal.cycleLength)

    let effectiveBedtime = max(now, latestBedtime)
    let maxSleep = max(0, wakeDeadline.timeIntervalSince(effectiveBedtime) - goal.fallAsleepLatency)
    let alarmCycles = Int(maxSleep / goal.cycleLength)
    let alarmTime = alarmCycles >= 1
        ? effectiveBedtime.addingTimeInterval(goal.fallAsleepLatency + Double(alarmCycles) * goal.cycleLength)
        : wakeDeadline

    return SleepPlan(
        wakeDeadline: wakeDeadline,
        latestBedtime: latestBedtime,
        sleepAvailableNow: sleepAvailableNow,
        cyclesAvailableNow: cyclesAvailableNow,
        alarmTime: alarmTime,
        alarmCycles: alarmCycles,
        isShortNight: sleepAvailableNow + 60 < goal.targetSleep
    )
}
```

- [ ] **Step 4: Тесты зелёные**

Run: `swift test --package-path Packages/SleepKit 2>&1 | tail -3`
Expected: all passed.

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(core): sleep-available-now, cycles, alarm on cycle boundary"
```

### Task 4: SleepCore — напоминание «пора укладываться» и просроченный дедлайн

**Files:**
- Modify: `Packages/SleepKit/Sources/SleepCore/Model.swift`
- Modify: `Packages/SleepKit/Sources/SleepCore/SleepPlanner.swift`
- Modify: `Packages/SleepKit/Tests/SleepCoreTests/SleepPlannerTests.swift`

- [ ] **Step 1: Падающие тесты (в конец файла)**

```swift
@Test func reminderFiresBeforeLatestBedtime() {
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Рейс", eventStart: t0.addingTimeInterval(hours(10))),
        goal: SleepGoal(),
        reminderLead: minutes(45)
    )
    #expect(plan?.reminderTime == t0)  // latestBedtime (t0+45м) − 45м
}

@Test func pastWakeDeadlineReturnsNil() {
    // prep 60м → wakeDeadline в прошлом
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Уже поздно", eventStart: t0.addingTimeInterval(minutes(30))),
        goal: SleepGoal()
    )
    #expect(plan == nil)
}
```

- [ ] **Step 2: Убедиться, что падают** (`swift test --package-path Packages/SleepKit`): ошибка `extra argument 'reminderLead' in call`.

- [ ] **Step 3: Реализация.** В `SleepPlan` добавить поле `public var reminderTime: Date` (сразу после `latestBedtime`). Сигнатуру и начало `plan` заменить на:

```swift
public static func plan(
    now: Date,
    deadline: Deadline,
    goal: SleepGoal,
    reminderLead: TimeInterval = 45 * 60
) -> SleepPlan? {
    let prep = deadline.prep ?? goal.defaultPrep
    let wakeDeadline = deadline.eventStart.addingTimeInterval(-prep)
    guard wakeDeadline > now else { return nil }
    let latestBedtime = wakeDeadline.addingTimeInterval(-(goal.targetSleep + goal.fallAsleepLatency))
    let reminderTime = latestBedtime.addingTimeInterval(-reminderLead)
    // … остальные вычисления без изменений …
```

и добавить `reminderTime: reminderTime` в конструктор результата (после `latestBedtime:`).

- [ ] **Step 4: Тесты зелёные** — `swift test --package-path Packages/SleepKit` → all passed (старые тесты тоже).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(core): bedtime reminder time + past-deadline guard"
```

### Task 5: SleepServices — сторы и TodayViewModel

**Files:**
- Create: `Packages/SleepKit/Sources/SleepServices/Stores.swift`
- Create: `Packages/SleepKit/Sources/SleepServices/TodayViewModel.swift`
- Create: `Packages/SleepKit/Tests/SleepServicesTests/TodayViewModelTests.swift`
- Delete: `Packages/SleepKit/Tests/SleepServicesTests/Placeholder.swift`, `Sources/SleepServices/SleepServices.swift`

- [ ] **Step 1: Падающий тест `TodayViewModelTests.swift`**

```swift
import Testing
import Foundation
import SleepCore
@testable import SleepServices

let t0 = Date(timeIntervalSince1970: 1_750_000_000)

private func makeDefaults() -> UserDefaults {
    let d = UserDefaults(suiteName: "sleepdi-tests")!
    d.removePersistentDomain(forName: "sleepdi-tests")
    return d
}

@MainActor @Test func setDeadlineProducesPlanAndPersists() {
    let defaults = makeDefaults()
    let vm = TodayViewModel(defaults: defaults, now: { t0 })
    vm.deadline = Deadline(title: "Рейс", eventStart: t0.addingTimeInterval(10 * 3600))
    #expect(vm.plan != nil)
    #expect(vm.plan?.cyclesAvailableNow == 5)

    // новая VM на тех же defaults поднимает дедлайн с диска
    let vm2 = TodayViewModel(defaults: defaults, now: { t0 })
    #expect(vm2.deadline?.title == "Рейс")
    #expect(vm2.plan != nil)
}

@MainActor @Test func clearingDeadlineClearsPlan() {
    let vm = TodayViewModel(defaults: makeDefaults(), now: { t0 })
    vm.deadline = Deadline(title: "X", eventStart: t0.addingTimeInterval(10 * 3600))
    vm.deadline = nil
    #expect(vm.plan == nil)
}
```

- [ ] **Step 2: Убедиться, что падает** (компиляция: `cannot find 'TodayViewModel' in scope`).

- [ ] **Step 3: Реализация. `Stores.swift`:**

```swift
import Foundation
import SleepCore

public struct SettingsStore: Sendable {
    private let defaults: UserDefaults
    public init(defaults: UserDefaults = .standard) { self.defaults = defaults }

    public var goal: SleepGoal {
        get {
            guard let data = defaults.data(forKey: "goal"),
                  let goal = try? JSONDecoder().decode(SleepGoal.self, from: data) else { return SleepGoal() }
            return goal
        }
        nonmutating set { defaults.set(try? JSONEncoder().encode(newValue), forKey: "goal") }
    }

    public var deadline: Deadline? {
        get {
            guard let data = defaults.data(forKey: "manualDeadline") else { return nil }
            return try? JSONDecoder().decode(Deadline.self, from: data)
        }
        nonmutating set {
            if let newValue { defaults.set(try? JSONEncoder().encode(newValue), forKey: "manualDeadline") }
            else { defaults.removeObject(forKey: "manualDeadline") }
        }
    }
}
```

`TodayViewModel.swift`:

```swift
import Foundation
import Observation
import SleepCore

@MainActor @Observable
public final class TodayViewModel {
    public private(set) var plan: SleepPlan?
    public var goal: SleepGoal {
        didSet { store.goal = goal; refresh() }
    }
    public var deadline: Deadline? {
        didSet { store.deadline = deadline; refresh() }
    }

    private let store: SettingsStore
    private let now: @Sendable () -> Date

    public init(defaults: UserDefaults = .standard, now: @escaping @Sendable () -> Date = { Date() }) {
        let store = SettingsStore(defaults: defaults)
        self.store = store
        self.now = now
        self.goal = store.goal
        self.deadline = store.deadline
        refresh()
    }

    public func refresh() {
        guard let deadline else { plan = nil; return }
        plan = SleepPlanner.plan(now: now(), deadline: deadline, goal: goal)
    }
}
```

- [ ] **Step 4: Тесты зелёные** (`swift test --package-path Packages/SleepKit` → all passed).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(services): SettingsStore + TodayViewModel"
```

### Task 6: SleepServices — планировщик напоминания

**Files:**
- Create: `Packages/SleepKit/Sources/SleepServices/BedtimeReminderPlanner.swift`
- Create: `Packages/SleepKit/Tests/SleepServicesTests/BedtimeReminderPlannerTests.swift`

- [ ] **Step 1: Падающий тест**

```swift
import Testing
import Foundation
import SleepCore
@testable import SleepServices

private actor SchedulerSpy: ReminderScheduling {
    var scheduled: [Date] = []
    var cancelCount = 0
    func scheduleReminder(at date: Date, title: String, body: String) async { scheduled.append(date) }
    func cancelReminder() async { cancelCount += 1 }
}

@Test func schedulesReminderWhenInFuture() async {
    let t0 = Date(timeIntervalSince1970: 1_750_000_000)
    let spy = SchedulerSpy()
    let planner = BedtimeReminderPlanner(scheduler: spy)
    let plan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Рейс", eventStart: t0.addingTimeInterval(11 * 3600)),
        goal: SleepGoal()
    )!
    await planner.sync(plan: plan, now: t0)
    #expect(await spy.scheduled == [plan.reminderTime])
}

@Test func cancelsWhenNoPlanOrReminderInPast() async {
    let t0 = Date(timeIntervalSince1970: 1_750_000_000)
    let spy = SchedulerSpy()
    let planner = BedtimeReminderPlanner(scheduler: spy)

    await planner.sync(plan: nil, now: t0)

    // короткая ночь: reminderTime в прошлом
    let shortPlan = SleepPlanner.plan(
        now: t0,
        deadline: Deadline(title: "Скоро", eventStart: t0.addingTimeInterval(5 * 3600)),
        goal: SleepGoal()
    )!
    await planner.sync(plan: shortPlan, now: t0)

    #expect(await spy.cancelCount == 2)
    #expect(await spy.scheduled.isEmpty)
}
```

- [ ] **Step 2: Убедиться, что падает** (`cannot find type 'ReminderScheduling' in scope`).

- [ ] **Step 3: Реализация `BedtimeReminderPlanner.swift`:**

```swift
import Foundation
import SleepCore

public protocol ReminderScheduling: Sendable {
    func scheduleReminder(at date: Date, title: String, body: String) async
    func cancelReminder() async
}

public struct BedtimeReminderPlanner: Sendable {
    private let scheduler: any ReminderScheduling
    public init(scheduler: any ReminderScheduling) { self.scheduler = scheduler }

    public func sync(plan: SleepPlan?, now: Date) async {
        guard let plan, plan.reminderTime > now else {
            await scheduler.cancelReminder()
            return
        }
        await scheduler.scheduleReminder(
            at: plan.reminderTime,
            title: "Пора укладываться 🌙",
            body: "Ляг до \(Self.timeString(plan.latestBedtime)), чтобы выспаться к завтрашнему."
        )
    }

    static func timeString(_ date: Date) -> String {
        date.formatted(date: .omitted, time: .shortened)
    }
}
```

- [ ] **Step 4: Тесты зелёные** (`swift test --package-path Packages/SleepKit` → all passed).

- [ ] **Step 5: Commit**

```bash
git add -A && git commit -m "feat(services): bedtime reminder planner with cancel semantics"
```

### Task 7: DesignSystem — палитра «Liquid Glass ночь» и компоненты

**Files:**
- Create: `SleepDI/DesignSystem/Palette.swift`
- Create: `SleepDI/DesignSystem/GlassCard.swift`
- Create: `SleepDI/DesignSystem/HeroCountdownView.swift`
- Create: `SleepDI/DesignSystem/NightTimelineView.swift`

Референс палитры — мокап `specs/mockups/visual-style.html`, вариант 3. UI-слой проверяется сборкой и превью, не юнитами.

- [ ] **Step 1: `Palette.swift`**

```swift
import SwiftUI

enum Palette {
    static let bgTop = Color(red: 0.17, green: 0.16, blue: 0.37)          // #2b2a5e
    static let bgBottom = Color(red: 0.04, green: 0.05, blue: 0.13)       // #0a0c20
    static let textPrimary = Color.white
    static let textSecondary = Color(red: 0.62, green: 0.65, blue: 0.85)  // #9da6d8
    static let accentSleep = Color(red: 0.65, green: 0.71, blue: 0.99)    // #a5b4fc
    static let accentGood = Color(red: 0.43, green: 0.91, blue: 0.72)     // #6ee7b7
    static let accentEvent = Color(red: 0.98, green: 0.75, blue: 0.14)    // #fbbf24

    static var nightBackground: some View {
        RadialGradient(colors: [bgTop, bgBottom], center: .init(x: 0.3, y: 0.1),
                       startRadius: 0, endRadius: 700)
            .ignoresSafeArea()
    }
}
```

- [ ] **Step 2: `GlassCard.swift`**

```swift
import SwiftUI

struct GlassCard<Content: View>: View {
    @ViewBuilder var content: Content

    var body: some View {
        content
            .padding(16)
            .frame(maxWidth: .infinity, alignment: .leading)
            .background(.ultraThinMaterial, in: RoundedRectangle(cornerRadius: 18))
            .overlay(
                RoundedRectangle(cornerRadius: 18)
                    .stroke(.white.opacity(0.16), lineWidth: 1)
            )
    }
}
// iOS 26: позже проверить замену материала на нативный .glassEffect(.regular, in:)
```

- [ ] **Step 3: `HeroCountdownView.swift`**

```swift
import SwiftUI
import SleepCore

struct HeroCountdownView: View {
    let plan: SleepPlan

    var body: some View {
        VStack(spacing: 6) {
            Text("если ляжешь сейчас")
                .font(.subheadline)
                .foregroundStyle(Palette.textSecondary)
            Text(Self.duration(plan.sleepAvailableNow))
                .font(.system(size: 64, weight: .ultraLight))
                .foregroundStyle(Palette.textPrimary)
                .contentTransition(.numericText())
            Text(plan.isShortNight
                 ? "⚠️ меньше цели — \(plan.cyclesAvailableNow) циклов"
                 : "✓ хватает на \(plan.cyclesAvailableNow) циклов")
                .font(.footnote)
                .foregroundStyle(plan.isShortNight ? Palette.accentEvent : Palette.accentGood)
        }
    }

    static func duration(_ interval: TimeInterval) -> String {
        let h = Int(interval) / 3600
        let m = (Int(interval) % 3600) / 60
        return "\(h)ч \(m)м"
    }
}

#Preview {
    ZStack {
        Palette.nightBackground
        HeroCountdownView(plan: SleepPlanner.plan(
            now: .now,
            deadline: Deadline(title: "Рейс", eventStart: .now.addingTimeInterval(10 * 3600)),
            goal: SleepGoal()
        )!)
    }
}
```

- [ ] **Step 4: `NightTimelineView.swift`**

```swift
import SwiftUI
import SleepCore

struct NightTimelineView: View {
    let plan: SleepPlan
    let now: Date

    var body: some View {
        GlassCard {
            VStack(alignment: .leading, spacing: 8) {
                GeometryReader { geo in
                    HStack(alignment: .bottom, spacing: 2) {
                        segment(width: geo.size.width * fraction(of: latency), height: 14,
                                color: Palette.textSecondary.opacity(0.4))
                        ForEach(0..<max(plan.alarmCycles, 1), id: \.self) { i in
                            segment(width: geo.size.width * fraction(of: cycleLength) - 2,
                                    height: i.isMultiple(of: 2) ? 30 : 24,
                                    color: Palette.accentSleep)
                        }
                        Spacer(minLength: 0)
                        segment(width: geo.size.width * fraction(of: prep), height: 14,
                                color: Palette.accentEvent)
                    }
                    .frame(height: 32, alignment: .bottom)
                }
                .frame(height: 32)

                HStack {
                    Text("отбой \(time(effectiveBedtime))")
                    Spacer()
                    Text("\(plan.alarmCycles) циклов")
                    Spacer()
                    Text("⏰ \(time(plan.alarmTime))")
                }
                .font(.caption2)
                .foregroundStyle(Palette.textSecondary)
            }
        }
    }

    private var effectiveBedtime: Date { max(now, plan.latestBedtime) }
    private var latency: TimeInterval { 15 * 60 }
    private var prep: TimeInterval { 60 * 60 }
    private var total: TimeInterval { plan.wakeDeadline.timeIntervalSince(effectiveBedtime) + prep }
    private var cycleLength: TimeInterval {
        plan.alarmCycles > 0
            ? plan.alarmTime.timeIntervalSince(effectiveBedtime.addingTimeInterval(latency)) / Double(plan.alarmCycles)
            : 90 * 60
    }

    private func fraction(of interval: TimeInterval) -> CGFloat {
        total > 0 ? CGFloat(interval / total) : 0
    }
    private func segment(width: CGFloat, height: CGFloat, color: Color) -> some View {
        RoundedRectangle(cornerRadius: 3).fill(color)
            .frame(width: max(width, 2), height: height)
    }
    private func time(_ d: Date) -> String { d.formatted(date: .omitted, time: .shortened) }
}
```

- [ ] **Step 5: Сборка**

```bash
xcodegen generate && xcodebuild -project SleepDI.xcodeproj -scheme SleepDI \
  -destination "platform=iOS Simulator,name=iPhone 17 Pro" -quiet build
```

Expected: `** BUILD SUCCEEDED **`.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat(ui): night palette, glass card, hero countdown, night timeline"
```

### Task 8: Экран «Сегодня» — сборка всего вместе

**Files:**
- Create: `SleepDI/Features/Today/TodayView.swift`
- Create: `SleepDI/Features/Today/EventEditorSheet.swift`
- Create: `SleepDI/Services/UNReminderScheduler.swift`
- Modify: `SleepDI/SleepDIApp.swift`

- [ ] **Step 1: `UNReminderScheduler.swift` (тонкий адаптер, без юнитов)**

```swift
import Foundation
import UserNotifications
import SleepServices

final class UNReminderScheduler: ReminderScheduling {
    private let id = "bedtime-reminder"

    func requestAuthorization() async -> Bool {
        let center = UNUserNotificationCenter.current()
        return (try? await center.requestAuthorization(options: [.alert, .sound])) ?? false
    }

    func scheduleReminder(at date: Date, title: String, body: String) async {
        let center = UNUserNotificationCenter.current()
        center.removePendingNotificationRequests(withIdentifiers: [id])
        let content = UNMutableNotificationContent()
        content.title = title
        content.body = body
        content.sound = .default
        let comps = Calendar.current.dateComponents([.year, .month, .day, .hour, .minute], from: date)
        let trigger = UNCalendarNotificationTrigger(dateMatching: comps, repeats: false)
        try? await center.add(UNNotificationRequest(identifier: id, content: content, trigger: trigger))
    }

    func cancelReminder() async {
        UNUserNotificationCenter.current().removePendingNotificationRequests(withIdentifiers: [id])
    }
}
```

- [ ] **Step 2: `EventEditorSheet.swift`**

```swift
import SwiftUI
import SleepCore

struct EventEditorSheet: View {
    @Environment(\.dismiss) private var dismiss
    @State private var title = "Подъём"
    @State private var eventStart = Calendar.current.date(
        bySettingHour: 8, minute: 0, second: 0,
        of: Calendar.current.date(byAdding: .day, value: 1, to: .now)!
    )!
    @State private var prepMinutes = 60.0

    let initial: Deadline?
    let onSave: (Deadline) -> Void

    var body: some View {
        NavigationStack {
            Form {
                TextField("Событие", text: $title)
                DatePicker("Начало", selection: $eventStart)
                VStack(alignment: .leading) {
                    Text("Сборы и дорога: \(Int(prepMinutes)) мин")
                    Slider(value: $prepMinutes, in: 15...240, step: 15)
                }
            }
            .navigationTitle("Завтрашнее событие")
            .toolbar {
                ToolbarItem(placement: .confirmationAction) {
                    Button("Готово") {
                        onSave(Deadline(title: title, eventStart: eventStart, prep: prepMinutes * 60))
                        dismiss()
                    }
                }
                ToolbarItem(placement: .cancellationAction) {
                    Button("Отмена") { dismiss() }
                }
            }
            .onAppear {
                if let initial {
                    title = initial.title
                    eventStart = initial.eventStart
                    prepMinutes = (initial.prep ?? 3600) / 60
                }
            }
        }
    }
}
```

- [ ] **Step 3: `TodayView.swift`**

```swift
import SwiftUI
import SleepCore
import SleepServices

struct TodayView: View {
    @State private var viewModel = TodayViewModel()
    @State private var showEditor = false
    private let scheduler = UNReminderScheduler()

    var body: some View {
        ZStack {
            Palette.nightBackground
            ScrollView {
                VStack(spacing: 20) {
                    if let plan = viewModel.plan {
                        HeroCountdownView(plan: plan)
                            .padding(.top, 40)
                        NightTimelineView(plan: plan, now: .now)
                        eventCard
                        GlassCard {
                            HStack {
                                Label("Будильник по циклам", systemImage: "alarm")
                                Spacer()
                                Text(plan.alarmTime.formatted(date: .omitted, time: .shortened))
                                    .foregroundStyle(Palette.accentGood)
                            }
                            .font(.callout)
                        }
                    } else {
                        emptyState.padding(.top, 120)
                    }
                }
                .padding(.horizontal, 20)
            }
        }
        .preferredColorScheme(.dark)
        .sheet(isPresented: $showEditor) {
            EventEditorSheet(initial: viewModel.deadline) { viewModel.deadline = $0 }
        }
        .task {
            _ = await scheduler.requestAuthorization()
            await syncReminder()
        }
        .onChange(of: viewModel.plan) { _, _ in
            Task { await syncReminder() }
        }
        .task {
            // тикаем раз в 30 секунд, чтобы «тающие» цифры жили
            while !Task.isCancelled {
                try? await Task.sleep(for: .seconds(30))
                viewModel.refresh()
            }
        }
    }

    private var eventCard: some View {
        GlassCard {
            HStack {
                VStack(alignment: .leading, spacing: 4) {
                    Text(viewModel.deadline?.title ?? "")
                        .foregroundStyle(Palette.textPrimary)
                    if let d = viewModel.deadline {
                        Text(d.eventStart.formatted(date: .abbreviated, time: .shortened))
                            .font(.caption)
                            .foregroundStyle(Palette.accentEvent)
                    }
                }
                Spacer()
                Button("Править") { showEditor = true }
                    .font(.callout)
            }
        }
    }

    private var emptyState: some View {
        VStack(spacing: 16) {
            Text("🌙").font(.system(size: 56))
            Text("К чему готовимся завтра?")
                .font(.title3)
                .foregroundStyle(Palette.textPrimary)
            Button("Добавить событие") { showEditor = true }
                .buttonStyle(.borderedProminent)
        }
    }

    private func syncReminder() async {
        await BedtimeReminderPlanner(scheduler: scheduler)
            .sync(plan: viewModel.plan, now: .now)
    }
}
```

- [ ] **Step 4: Подключить в `SleepDIApp.swift`** — заменить `Text("SleepDI")` на `TodayView()`.

- [ ] **Step 5: Сборка + запуск в симуляторе**

```bash
xcodegen generate
xcodebuild -project SleepDI.xcodeproj -scheme SleepDI \
  -destination "platform=iOS Simulator,name=iPhone 17 Pro" -quiet build
xcrun simctl boot "iPhone 17 Pro" 2>/dev/null || true
xcrun simctl install booted ~/Library/Developer/Xcode/DerivedData/SleepDI-*/Build/Products/Debug-iphonesimulator/SleepDI.app
xcrun simctl launch booted com.shalm.sleepdi
xcrun simctl io booted screenshot today-empty.png
```

Expected: BUILD SUCCEEDED; приложение запускается без краша, на скриншоте пустой стейт «К чему готовимся завтра?». Скриншот сохрани в репо не надо — просто покажи пользователю в отчёте.

- [ ] **Step 6: Commit**

```bash
git add -A && git commit -m "feat(app): Today screen with manual event, alarm preview, bedtime reminder"
```

### Task 9: Финал этапа

**Files:**
- Create: `README.md`

- [ ] **Step 1: Полный прогон**

```bash
swift test --package-path Packages/SleepKit 2>&1 | tail -3
xcodebuild -project SleepDI.xcodeproj -scheme SleepDI \
  -destination "platform=iOS Simulator,name=iPhone 17 Pro" -quiet build
```

Expected: все тесты зелёные, BUILD SUCCEEDED.

- [ ] **Step 2: README.md**

```markdown
# SleepDI

«Взлётная полоса сна»: сколько сна получишь, если ляжешь сейчас.
Спека и планы: brain → `PROJECTS/SLEEPDI/` (Mac: `~/brain/PROJECTS/SLEEPDI/`).

## Сборка
- `brew install xcodegen`
- `xcodegen generate && open SleepDI.xcodeproj`
- Тесты ядра: `swift test --package-path Packages/SleepKit`

Stage 1: ручное событие + расчёт + напоминание. Stage 2: EventKit/HealthKit. Stage 3: AlarmKit.
```

- [ ] **Step 3: Tag + commit**

```bash
git add -A && git commit -m "docs: README" && git tag v0.1.0-stage1
```

- [ ] **Step 4: Отчёт пользователю** — что сделано, скриншот симулятора, и два ручных шага, которые может сделать только человек: (а) открыть проект в Xcode, выбрать Team в Signing & Capabilities и запустить на физическом iPhone; (б) вечером проверить реальное уведомление «пора укладываться».

---

## Self-review (выполнен при написании плана)

- **Покрытие Stage 1 спеки:** расчётная модель §3 → Task 2–4; экран «Сегодня» с ручным событием §4/§10-1 → Task 5, 8; уведомление «пора укладываться» → Task 6, 8; DesignSystem §5 → Task 7; тесты §9 → Task 2–6. EventKit/HealthKit/AlarmKit — сознательно вынесены в Stage 2/3 (отдельные планы).
- **Плейсхолдеров нет:** каждый код-шаг содержит полный код, каждая команда — ожидаемый результат.
- **Консистентность типов:** `SleepGoal/Deadline/SleepPlan` и `SleepPlanner.plan(now:deadline:goal:reminderLead:)` единообразны во всех задачах; `ReminderScheduling` (Task 6) реализуется `UNReminderScheduler` (Task 8); `TodayViewModel(defaults:now:)` из Task 5 используется в Task 8 с дефолтными аргументами.

## Provenance

Formalized by Open Design from candidate 10037a0e-0bd2-4b87-8a47-111ab11009ea.
