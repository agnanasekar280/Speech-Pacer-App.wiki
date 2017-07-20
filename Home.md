Welcome to the Speech-Pacer-App wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
SpeechPacer is an application to help people pace themselves while they are presenting their own speeches. Not only will they be able to keep track of their time using the timer feature, they will be able to pace themselves appropriately using the built-in local notifications/alert feature. 

#### Audience
SpeechPacer is an application for people who regularly give timed/rehearsed speeches, whether it be at conferences, meetings, or speech and debate tournaments...

#### Experience
The user sets timers for different speeches and can choose from a list of timers once they have been created. Clicking on a timer/speech from the list will take the user to a timer page where they can control(start/stop/reset) the timer and receive notifications during the countdown (notifications are based on the timer setup).

[Back to top ^](#)

---

### Technical

#### Screens
ChooseTimer, Timer, SetTimer(to add timer), Settings

#### External services


#### Views, View Controllers, and other Classes
* Views
  * ChooseTimerView, SetTimerView, SettingsView, TimerView
* View Controllers
  * ChooseTimerViewController, SetNewTimerController, MainTabBarController, SettingsViewController
* Other Classes
  * 

#### Data models
* Coredata

[Back to top ^](#)

---

### MVP Milestones
The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!

#### Week 1
_planing your app_
* Day 1, 2, 3: Figure out specific app design. Day 4, 5: Set up all Views, Classes, ViewControllers, and listViews.

UPDATE: HERE ARE SKETCHES OF APP DESIGN
https://docs.google.com/drawings/d/1qRQvSPpb81hx5Svw5oVnsdPltVDcSDdSD8PjTtE8o6c/edit 

#### Week 2
_finishing a usable build_
* Day 1: Implement design
* Day 2: Continue implementing design
* Day 3: build countdown timer
   * Morning: BobaBeacon (3 hours)
   * Afternoon/at home: finish up CoreData for ChooseTimerView using MakeschoolNotes (Dream data type)(2 hours)
* Day 4: 
   * Boba Beacon (morning)
   * fix bugs
   * figure out how to print timer label properly
* Day 5: 
   * figure out how to print timer label properly
   * transfer whatever time selected to realtimerviewcontroller (make variable called speechtime...)

#### Week 3, 4, 5, 6 
* Work on group app.
* figure out alert view controller for notifications within app
*work on UI

[Back to top ^](#)