# Overview
All of these architecture design patterns have a Model and a View. The Model is responsible for the data and the rules for the data. This holds things like a Person with a name and birthday, which may be loaded from or saved to a server. The Model is in charge of interacting with the server (saving and downloading) and the rules for the data (birthday format, length of name).

The View is what the user sees. The labels, the buttons, everything the user interacts with.

## Model-View-Controller (MVC)
In the MVC design, the controller is the middleman for the Model and View. It takes data from the Model and gives it to the View to present to the user.

One of the benefits of this design is that it is easy to remember all the components, and for a small project it can be well managed. One of the downfalls of this design is that when apps increase in complexity, the controller can become difficult to manage. The problem is that on iOS the controller is a UIViewController. This means that the UI and the controller are sharing the same space, so all the logic piles into one UI object and it can grow very large (often called "Massive View Controller"). Because of this, the code cannot be tested without creating a real UI.

## Model-View-Presenter (MVP)
In MVP, the view controller becomes the View itself, and the Presenter is now in charge of managing things between the Model and the View. The controller in MVC was responsible for what was presented and made the decisions on what needed to be presented. In MVP, all the decision making is moved to the Presenter, and the view controller is only responsible for drawing the screen and passing along user actions. The Presenter talks to the View through a protocol, so it never touches UIKit directly.

The benefit of this is that the Presenter can be tested without creating any UI. In a test you can give the Presenter a fake View and check what it was told to show. Some downfalls are that every screen needs a Presenter, a View protocol, and a view controller, which means lots of starting code. Every update to the screen is also a manual call, so if the Presenter forgets one, the screen gets out of sync. It also does not work well with SwiftUI. SwiftUI does not let you tell a View to change, so MVP works best in UIKit apps.

## Model-View-ViewModel (MVVM)
In this design pattern we move away from the Presenter giving "commands" on what to present and introduce "state". The ViewModel holds the state for its screen (`rows`, `isLoading`) and has actions that can happen (methods like `load()`). Unlike the Presenter, the ViewModel doesn't know the View exists. It only changes its own properties, and the View watches them. The View is bound to the ViewModel's properties, so anytime something in the ViewModel changes, the View will follow.

Some of the benefits of using this design are that it's easily testable. You can just call methods and make sure your state is working as you expect, with no fake View needed. The screen also stays in sync automatically, since the View always reflects the current state. It is also a natural fit for SwiftUI, so it works best when building in SwiftUI. Some of the cons are that ViewModels can get bloated as well, and because updates happen through binding instead of direct calls, it can be harder to trace why the screen changed. It can also be overkill for very simple screens.

## Why MVVM for the Reunion App
For a SwiftUI app like the reunion app, MVVM is the natural choice. SwiftUI is built around Views reacting to state, which is exactly how MVVM works, while MVC and MVP were designed for UIKit's style of directly changing the View. MVVM also gives us testable logic outside the View without MVP's boilerplate. The tradeoffs are that data flow can be harder to trace and ViewModels can grow large, but for our app the benefits outweigh them.