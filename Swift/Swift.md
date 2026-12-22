I've gone through your **INT372: iPhone Application Programming** syllabus.

Your viva preparation should focus on two types of questions:

1. **Swift syntax and concepts:** Optional binding, `if let`, `guard let`, closures, structs, classes, enums, optionals, etc. Expect teachers to ask you to explain small code snippets.
    
2. **Differences between features:** UIKit controls, navigation controller vs segue, UITableView vs UICollectionView, MVC vs MVVM, iOS vs macOS, SQLite vs other storage approaches, etc.
    

I'll organize this unit-wise, with questions followed by answers you can actually speak in a viva.

# **Unit 1 – Swift programming**

High priority

**Start here: Swift syntax and fundamentals**

## **1. Optionals and optional binding**

**Q1. What is an optional in Swift?**

An optional is a variable that can either contain a value or contain `nil` (no value).

```
var name: String? = "Keshav"
var age: Int? = nil
```

The `?` indicates that the variable is optional.

**Q2. What is optional binding?**

Optional binding is a way of safely extracting a value from an optional using `if let` or `guard let`.

```
var name: String? = "Keshav"

if let unwrappedName = name {
    print(unwrappedName)
}
```

If `name` contains a value, it gets assigned to `unwrappedName`. Otherwise, the block is skipped.

**Q3. What is the difference between** `if let` **and** `guard let`**?**

|`if let`|`guard let`|
|---|---|
|Used for conditional unwrapping|Used for early-exit unwrapping|
|Variable is available inside the block|Variable is available after the guard|
|Execution continues after the block|Requires an exit statement if binding fails|
|Useful for local conditions|Useful for validation|

Example:

```
if let age = userAge {
    print(age)
}
```

Using guard:

```
guard let age = userAge else {
    return
}

print(age)
```

**Q4. What is force unwrapping?**

Force unwrapping uses `!` to extract a value from an optional.

```
var name: String? = "John"
print(name!)
```

It can cause a runtime crash if the optional contains `nil`.

**Q5. What is the difference between** `?` **and** `!`**?**

- `?` declares an optional variable or enables optional chaining.
    
- `!` can force unwrap an optional, asserting that it contains a value.
    

**Q6. What is nil coalescing?**

The `??` operator provides a default value when an optional is nil.

```
var username: String? = nil
let name = username ?? "Guest"
```

The resulting value is `"Guest"`.

**Q7. What is optional chaining?**

Optional chaining safely accesses properties, methods or subscripts of an optional.

```
let length = username?.count
```

If `username` is nil, the expression returns nil rather than crashing.

## **2. Other Swift fundamentals**

**Q8. Difference between** `let` **and** `var`**?**

- `let` declares a constant whose value cannot be reassigned.
    
- `var` declares a variable whose value can be changed.
    

**Q9. Difference between Array and Dictionary?**

|Array|Dictionary|
|---|---|
|Stores ordered elements|Stores key-value pairs|
|Accessed using index|Accessed using key|
|Index starts at 0|Keys are used for lookup|
|Can contain duplicate values|Keys must be unique|

**Q10. What is a Set?**

A Set is an unordered collection of unique elements. It does not allow duplicate values.

**Q11. Difference between Struct and Class?**

|Struct|Class|
|---|---|
|Value type|Reference type|
|Copied when assigned|References the same instance|
|Does not support inheritance|Supports inheritance|
|Generally used for simple data models|Useful for shared state and object-oriented designs|

**Q12. What is a class in Swift?**

A class is a blueprint for creating objects. It contains properties and methods.

```
class Student {
    var name = "John"

    func display() {
        print(name)
    }
}
```

**Q13. What is an initializer?**

An initializer is a special method used to initialize an object or instance.

```
init(name: String) {
    self.name = name
}
```

**Q14. What is an enum?**

An enum is a user-defined type that groups related values.

```
enum Direction {
    case north, south, east, west
}
```

**Q15. What is a closure?**

A closure is a self-contained block of code that can be passed around and executed later. It is similar to an anonymous function.

```
let greet = {
    print("Hello")
}

greet()
```

**Q16. What is the difference between a function and a closure?**

- A function is a named block of code.
    
- A closure is an unnamed or anonymous block of code that can be stored in variables and passed as an argument.
    

**Q17. What is** `guard` **in Swift?**

`guard` is used to check a condition and exit the current scope if the condition is not satisfied.

**Q18. What is** `self` **in Swift?**

`self` refers to the current instance of a class or struct. It is often used to distinguish instance properties from parameters with the same name.

# **Unit 2 – MVVM, Xcode and iOS development**

Very high priority

## **1. MVVM architecture**

**Q19. What is MVVM?**

MVVM stands for Model-View-ViewModel. It is an architectural pattern used to separate the user interface from business logic and data.

It has three components:

- **Model:** Handles application data and business logic.
    
- **View:** Displays the user interface.
    
- **ViewModel:** Acts as an intermediary between Model and View, preparing data for display.
    

**Q20. Why do we use MVVM?**

- Separation of concerns.
    
- Easier testing and debugging.
    
- Better code organization.
    
- Easier maintenance and scalability.
    

**Q21. Difference between MVC and MVVM?**

|MVC|MVVM|
|---|---|
|Model-View-Controller|Model-View-ViewModel|
|Controller handles UI logic and coordinates data|ViewModel handles presentation logic|
|Controller can become large|Logic is distributed more clearly|
|View interacts through Controller|View observes or receives data from ViewModel|

**Q22. What is a ViewController?**

A ViewController manages a screen or a portion of the application's user interface. It handles user interactions and coordinates between the view and application data.

**Q23. What is Xcode?**

Xcode is Apple's official IDE for developing applications for iOS, macOS, watchOS and other Apple platforms.

It provides:

- Code editor.
    
- Interface Builder.
    
- Simulator.
    
- Debugging tools.
    
- Build and deployment tools.
    

## **2. Xcode components**

**Q24. What is Interface Builder?**

Interface Builder is a visual tool in Xcode used to design application interfaces by dragging and dropping UI components.

**Q25. What is an Attribute Inspector?**

It is used to configure the properties of selected UI elements, such as text, colour, font, alignment and background.

**Q26. What is an Outlet?**

An IBOutlet connects a UI component designed in Interface Builder to a variable in Swift code.

```
@IBOutlet weak var nameLabel: UILabel!
```

This allows us to access and modify the label programmatically.

**Q27. What is an IBAction?**

An IBAction connects a user interaction, such as a button click, to a function in Swift.

```
@IBAction func buttonClicked(_ sender: UIButton) {
    print("Button clicked")
}
```

**Q28. Difference between IBOutlet and IBAction?**

|IBOutlet|IBAction|
|---|---|
|Connects UI to a variable|Connects UI to a function|
|Used to access UI components|Used to handle events|
|Usually interacts with properties|Usually handles user actions|

**Q29. What is the Application Delegate?**

AppDelegate manages application-level events and lifecycle transitions. It handles events such as application launch and termination.

**Q30. What is the Simulator?**

It is a tool provided by Xcode that allows developers to run and test iOS applications on simulated Apple devices without requiring a physical iPhone.

**Q31. What is the Navigator Pane?**

It provides access to project files, folders, search results, issues, debugging information and other project resources.

**Q32. What is the Utility Pane?**

It displays inspectors and libraries used to configure interface elements and manage their properties.

**Q33. What is the Activity Life Cycle?**

It describes the different states an iOS application moves through while running.

Common application states include:

- Not Running
    
- Inactive
    
- Active
    
- Background
    
- Suspended
    

**Q34. Difference between Active and Background states?**

- Active: The application is in the foreground and receiving user interaction.
    
- Background: The application is not in the foreground but may still execute permitted tasks.
    

# **Unit 3 – UIKit controls**

Very high priority

This unit is particularly important because teachers can show you a control and ask its purpose, properties and differences.

## **1. Basic UIKit controls**

**Q35. What is UIKit?**

UIKit is Apple's framework for building and managing graphical user interfaces in iOS applications.

It provides controls such as buttons, labels, text fields, switches, sliders and table views.

**Q36. What is UIButton?**

UIButton is a control that responds to user interactions, typically a tap, and performs an associated action.

**Q37. Difference between UIButton and UILabel?**

- UIButton is interactive and responds to user actions.
    
- UILabel is used only to display text.
    

**Q38. What is UITextField?**

UITextField is used to accept single-line text input from users.

Examples include username, email and password fields.

**Q39. Difference between UITextField and UITextView?**

|UITextField|UITextView|
|---|---|
|Single-line input by default|Supports multiple lines|
|Suitable for short inputs|Suitable for long text|
|Commonly used for names and passwords|Commonly used for descriptions and notes|

**Q40. What is keyboard handling?**

Keyboard handling involves managing the appearance and disappearance of the keyboard and adjusting the interface so that input fields remain accessible.

**Q41. What is UISwitch?**

UISwitch is a control that allows users to toggle between two states: ON and OFF.

Example: Enabling dark mode.

**Q42. What is UIImageView?**

UIImageView is used to display images inside an application.

**Q43. What is UISegmentedControl?**

It allows users to select one option from multiple segments.

Example: Selecting Male/Female or Day/Week/Month.

**Q44. Difference between UISwitch and UISegmentedControl?**

- UISwitch represents a binary ON/OFF state.
    
- UISegmentedControl provides multiple mutually exclusive choices.
    

**Q45. What is UISlider?**

UISlider allows users to select a value from a continuous range by moving a thumb along a track.

Example: Volume or brightness control.

**Q46. Difference between UISlider and UIStepper?**

- UISlider allows continuous adjustment across a range.
    
- UIStepper increases or decreases values in defined increments using plus and minus buttons.
    

**Q47. What is UIProgressView?**

It visually indicates the progress of a task, such as downloading or uploading a file.

**Q48. What is UIAlertView?**

UIAlertView was an older UIKit class used to display alerts. It is deprecated and replaced by UIAlertController.

**Q49. What is UIAlertController?**

It displays alerts or action sheets to communicate information or ask users to choose an action.

**Q50. Difference between Alert and Action Sheet?**

|Alert|Action Sheet|
|---|---|
|Displays important information or asks for confirmation|Presents a list of available actions|
|Typically used for warnings and confirmations|Used for choosing between actions|
|Can have buttons|Usually contains multiple action options|

**Q51. What is UIView?**

UIView is the fundamental building block of the iOS user interface. It represents a rectangular area that can display content and handle user interactions.

**Q52. Difference between UIView and UIViewController?**

- UIView represents the visual content.
    
- UIViewController manages a screen and its associated views.
    

## **2. Navigation and multiple views**

**Q53. What is a Multi-view Application?**

An application that contains multiple screens or views and allows users to navigate between them.

**Q54. What is a Segue?**

A segue represents a transition from one ViewController to another in a storyboard.

**Q55. What is a Navigation Controller?**

UINavigationController manages a stack of ViewControllers and provides navigation between screens, generally using a navigation bar and a back button.

**Q56. Difference between Segue and Navigation Controller?**

This is a common viva comparison.

|Segue|Navigation Controller|
|---|---|
|Represents a transition between screens|Manages a stack of screens|
|Defines how one screen transitions to another|Manages navigation history|
|Can be used with different presentation styles|Commonly uses push/pop navigation|
|Can be triggered from storyboard|Provides navigation management|

**Q57. What is the difference between Push and Present?**

- **Push:** Adds a ViewController to the navigation stack. The user can generally go back using the navigation bar.
    
- **Present:** Displays a ViewController modally over the current screen. It is usually dismissed rather than popped.
    

**Q58. How do you pass data between ViewControllers?**

We can pass data through properties.

For example, the first ViewController assigns a value to a property of the second ViewController before navigating to it.

**Q59. What is a Navigation Stack?**

It is a Last In, First Out (LIFO) collection of ViewControllers managed by a Navigation Controller.

The latest pushed screen is the first one popped.

**Q60. What are push and pop operations?**

- Push adds a new ViewController to the navigation stack.
    
- Pop removes the current ViewController and returns to the previous one.
    

# **Unit 4 – TableViews**

High priority

**Q61. What is UITableView?**

UITableView is a UIKit component used to display data in a vertically scrolling list of rows.

Examples include contacts, settings and messages.

**Q62. What is a UITableViewCell?**

It represents an individual row inside a UITableView. It contains the content displayed for that particular item.

**Q63. What is the DataSource of a TableView?**

The DataSource provides the data that a TableView needs to display.

It commonly implements:

- `numberOfRowsInSection`
    
- `cellForRowAt`
    

**Q64. What is a Delegate in UITableView?**

The Delegate handles user interactions and controls certain behaviours of the TableView.

For example, handling a row selection through:

```
didSelectRowAt
```

**Q65. Difference between DataSource and Delegate?**

|DataSource|Delegate|
|---|---|
|Provides data|Handles interactions and behaviour|
|Defines number of rows|Handles row selection|
|Configures cells|Handles events such as selection|

**Q66. What is cell reuse?**

Cell reuse is an optimization technique where previously created cells are reused instead of continuously creating new ones.

This improves memory efficiency and scrolling performance.

**Q67. What is dequeueReusableCell?**

It retrieves a reusable cell from the TableView's reuse queue.

```
let cell = tableView.dequeueReusableCell(
    withIdentifier: "cell",
    for: indexPath
)
```

**Q68. What is IndexPath?**

IndexPath identifies the location of an item in a TableView or CollectionView.

It generally contains:

- Section number.
    
- Row number (or item number in a CollectionView).
    

**Q69. What are sections in UITableView?**

Sections divide the TableView into logical groups of rows.

For example, contacts can be grouped alphabetically.

**Q70. Difference between Plain and Grouped TableView?**

- Plain: Displays rows in a continuous list, optionally divided into sections.
    
- Grouped: Visually separates sections into distinct groups.
    

**Q71. What are indexed sections?**

Indexed sections allow users to quickly navigate through sections using an index displayed along the side of the TableView.

**Q72. What are Header and Footer in UITableView?**

- Header appears above a section or table.
    
- Footer appears below a section or table.
    

They can display titles, descriptions or other content.

**Q73. Difference between UITableView and UICollectionView?**

[Creating Custom UITableViewCell using Nib (.xib) files in XCode | by Musawir A. Shah | Medium](https://images.openai.com/static-rsc-4/hIxDpIZSyHujgxqISBqkqMUg8--KezfLWrco1QYXVvIgt4V8mhNAlygROIg0rHLYmtMOsth5AFGecG2ZXWoB3sEF5CyQv0qu2AlX8aomg23CPBvN4SGvMLthyGd0-ppe8RGH9H-yhb5fy-CjGbH1sPlfCOmBumgymB3nQGZj698?purpose=inline)

[UICollectionView Tutorial: Getting Started | Kodeco](https://images.openai.com/static-rsc-4/kZXLCp8gcLrOMiOb5YWyt9YqeVSo0EanjgK4_nTSmj3hswyddfZ_Q7p_kbF5t6mcpRU3yl42eiwxOZOTJXby24n9Ax_ZUq8bK7th33ZI8nCOhCFFmjVEDEDwvJA7kV9JeRFD-dj8YB8lI3ny8PEswGXVBcq6sP8696K77L_Qw9c?purpose=inline)

[Making a Simple Photo Gallery Using UICollectionView (Swift 5) | by Yasarkorkmaz | The Startup | Medium](https://images.openai.com/static-rsc-4/0NX3jEO1EYjF6oABKenziYadBfTzSeuTaAMipV_UuMCi1QcMwVasRbWuMDkV82IorL8smK8C9rpzH6uyMV6y_MKxhsU0yShxUZjnF5Fe4VwCFw911VxSxAoJ1TbFlqC8CER1s0ijAT0Zv4OOPnkkwZCprk9Dz-n-9hQG35NX_Sw?purpose=inline)

6

|UITableView|UICollectionView|
|---|---|
|Primarily displays list-based data|Supports flexible layouts|
|Traditionally arranged in rows|Supports grids, lists and custom layouts|
|Uses UITableViewCell|Uses UICollectionViewCell|
|Good for contacts and settings|Good for photo galleries and product grids|

**Q74. What happens when a user selects a TableView row?**

The delegate method `didSelectRowAt` is called, allowing the application to respond to the selection.

# **Unit 5 – iOS project templates and advanced components**

## **1. Auto Layout**

**Q75. What is Auto Layout?**

Auto Layout is a constraint-based system used to create responsive interfaces that adapt to different screen sizes and orientations.

**Q76. What are Constraints?**

Constraints define the relationships between UI elements.

Examples:

- Width and height.
    
- Leading and trailing.
    
- Top and bottom.
    
- Center alignment.
    

**Q77. Difference between Frame and Auto Layout?**

|Frame|Auto Layout|
|---|---|
|Uses fixed coordinates and dimensions|Uses constraints|
|Can be difficult to adapt to different screens|Adapts to different screen sizes|
|Position is manually specified|Position is calculated from constraints|

**Q78. What is a StackView?**

UIStackView organizes multiple views horizontally or vertically while managing their layout automatically.

**Q79. What is a UIToolbar?**

UIToolbar displays a collection of buttons or controls for performing actions.

**Q80. Difference between UIToolbar and UITabBar?**

|UIToolbar|UITabBar|
|---|---|
|Displays action-related controls|Provides navigation between major app sections|
|Usually used for actions|Used to switch between screens or sections|
|Can be placed at different positions|Usually located at the bottom|

## **2. Audio and video**

**Q81. What is AVPlayer?**

AVPlayer is part of Apple's AVFoundation framework. It is used to play local or remote audio and video media.

**Q82. What is AVPlayerViewController?**

It is a view controller that provides a standard playback interface for AVPlayer, including playback controls.

**Q83. Difference between AVPlayer and AVPlayerViewController?**

- AVPlayer handles media playback.
    
- AVPlayerViewController provides the user interface for controlling playback.
    

**Q84. What is AVFoundation?**

AVFoundation is an Apple framework used for handling audiovisual media, including recording, playback and processing.

## **3. Database and storage**

**Q85. What is SQLite?**

SQLite is a lightweight, serverless, relational database engine that stores data in a local database file.

**Q86. Why use SQLite in iOS?**

- Local data storage.
    
- No separate database server required.
    
- Supports SQL queries.
    
- Suitable for structured application data.
    

**Q87. What is CRUD?**

CRUD represents the four basic database operations:

- Create
    
- Read
    
- Update
    
- Delete
    

**Q88. Difference between SQLite and Core Data?**

|SQLite|Core Data|
|---|---|
|Relational database engine|Object graph and persistence framework|
|Uses SQL queries|Uses managed objects and contexts|
|Tables and rows|Entities and objects|
|Database management is more explicit|Provides built-in object management|

**Q89. What is a Primary Key?**

A primary key uniquely identifies each record in a database table.

**Q90. What is a Foreign Key?**

A foreign key establishes a relationship between tables by referencing a key in another table.

# **Unit 6 – Web Services and MapKit**

**Q91. What is MapKit?**

MapKit is Apple's framework for displaying maps and integrating mapping functionality into iOS applications.

**Q92. What is MKMapView?**

MKMapView is a UI component used to display maps inside an iOS application.

**Q93. What is an Annotation in MapKit?**

An annotation is a marker placed on a map to represent a specific location.

**Q94. What is WKWebView?**

WKWebView is a UIKit component used to display web content inside an iOS application.

**Q95. Difference between WKWebView and Safari?**

|WKWebView|Safari|
|---|---|
|Embedded inside an application|Standalone web browser|
|Used to display web content within an app|Used for general web browsing|
|Controlled by the host application|Controlled by the browser|

**Q96. Difference between UIWebView and WKWebView?**

- UIWebView was the older component for displaying web content.
    
- WKWebView is its modern replacement, offering better performance and a separate web-content process.
    
- UIWebView is deprecated.
    

**Q97. What is a Web Service?**

A Web Service allows an application to communicate with a remote server and exchange data over a network.

**Q98. What is an API?**

An API (Application Programming Interface) defines how different software components communicate with each other.

**Q99. What is JSON?**

JSON stands for JavaScript Object Notation. It is a lightweight data-interchange format commonly used in APIs.

**Q100. What is the difference between GET and POST?**

|GET|POST|
|---|---|
|Retrieves data|Submits data|
|Parameters often appear in URL|Data is generally sent in request body|
|Intended for reading resources|Often used for creating or processing resources|

# **Practical-based viva questions**

Your syllabus specifically lists eight practicals. Teachers may ask what you implemented, which component you used, and why.

|Practical|Questions you should prepare|
|---|---|
|Basic iOS app|What is Xcode? What is a ViewController?|
|Responsive UI|What is Auto Layout? What are constraints?|
|UIKit controls|Difference between UITextField and UITextView?|
|UITableView|What are DataSource and Delegate?|
|Navigation Controller|What is Push and Pop?|
|AVPlayer|Difference between AVPlayer and AVPlayerViewController?|
|WKWebView|How do you load a website inside an app?|
|SQLite|What is CRUD? What is a primary key?|

These practicals are explicitly mentioned in your course outline.

## **Some practical implementation questions**

**Q101. How do you load a website using WKWebView?**

```
let url = URL(string: "https://www.google.com")!
let request = URLRequest(url: url)
webView.load(request)
```

**Q102. How do you create a button programmatically?**

```
let button = UIButton(type: .system)
button.setTitle("Click Me", for: .normal)
```

**Q103. How do you display an image?**

```
imageView.image = UIImage(named: "photo")
```

**Q104. How do you access text entered in a UITextField?**

```
let name = textField.text
```

**Q105. How do you check whether a switch is ON?**

```
if mySwitch.isOn {
    print("ON")
} else {
    print("OFF")
}
```

**Q106. How do you navigate to another ViewController programmatically?**

```
let vc = storyboard?.instantiateViewController(
    withIdentifier: "SecondVC"
)

navigationController?.pushViewController(vc!, animated: true)
```

**Q107. How do you play a video using AVPlayer?**

```
let url = URL(fileURLWithPath: videoPath)
let player = AVPlayer(url: url)

let playerVC = AVPlayerViewController()
playerVC.player = player

present(playerVC, animated: true) {
    player.play()
}
```

# **Important differences – Quick revision sheet**

These are the comparisons I'd prioritize before your viva.

|Concept 1|Concept 2|Main difference|
|---|---|---|
|`let`|`var`|Constant vs mutable variable|
|`if let`|`guard let`|Conditional unwrapping vs early exit|
|`?`|`!`|Optional declaration/access vs force unwrapping|
|Struct|Class|Value type vs reference type|
|Array|Dictionary|Indexed elements vs key-value pairs|
|Function|Closure|Named function vs self-contained code block|
|IBOutlet|IBAction|UI variable connection vs action connection|
|MVC|MVVM|Controller-based vs ViewModel-based architecture|
|UIButton|UILabel|Interactive vs display-only|
|UITextField|UITextView|Single-line vs multiline|
|UISwitch|UISegmentedControl|Binary vs multiple choices|
|UISlider|UIStepper|Continuous vs incremental adjustment|
|Alert|Action Sheet|Message/confirmation vs action selection|
|Push|Present|Navigation stack vs modal presentation|
|Delegate|DataSource|Handles behaviour vs provides data|
|UITableView|UICollectionView|List-oriented vs flexible layouts|
|Frame|Auto Layout|Fixed geometry vs constraints|
|Toolbar|TabBar|Actions vs section navigation|
|AVPlayer|AVPlayerViewController|Playback engine vs playback UI|
|SQLite|Core Data|Relational database vs object persistence framework|
|WKWebView|Safari|Embedded web content vs standalone browser|

# **Swift code snippets your teacher might ask you to explain**

This is especially important given what you've heard about optional binding.

**1. What will be the output?**

```
var number: Int? = 10

if let value = number {
    print(value)
} else {
    print("Nil")
}
```

Answer: `10`

**2. What happens here?**

```
var name: String? = nil

let result = name ?? "Guest"

print(result)
```

Answer: `Guest`

**3. Explain this code.**

```
func checkAge(_ age: Int?) {
    guard let age = age else {
        print("Age not provided")
        return
    }

    print(age)
}
```

Answer: It checks whether the optional age contains a value. If it is nil, the function exits. Otherwise, it prints the unwrapped age.

**4. What is the output?**

```
var numbers = [10, 20, 30]

numbers.append(40)

print(numbers[2])
```

Answer: `30`

**5. Explain this closure.**

```
let add = { (a: Int, b: Int) -> Int in
    return a + b
}

print(add(5, 10))
```

Answer: It creates a closure accepting two integers and returning their sum. Output is `15`.

**6. What is the difference between these?**

```
var x = 10
var y = x
y = 20
```

And:

```
class Student {
    var marks = 10
}

let a = Student()
let b = a
b.marks = 20
```

Answer: In the first example, integers are value types, so changing `y` doesn't change `x`. In the second, both variables refer to the same class instance, so changing `b.marks` also changes the value accessed through `a`.

# **How I'd prioritize your preparation**

## **Viva preparation priority**

**Swift fundamentals**

Highest

Optionals, optional binding, guard, closures, structs, classes, enums.

**UIKit and navigation**

Highest

Controls, outlets, actions, segues, push/pop, ViewControllers.

**TableView and MVVM**

High

Delegate, DataSource, cell reuse, MVC vs MVVM.

**Auto Layout, SQLite, AVPlayer**

High

Constraints, CRUD, media playback.

**MapKit and Web Services**

Medium

WKWebView, APIs, JSON, HTTP methods, annotations.

# **Let's prepare like an actual viva**

I'd recommend doing this interactively rather than just reading 100 answers.

I'll act as your examiner:

- Ask one question at a time.
    
- Include Swift code snippets where you need to predict output or identify errors.
    
- Ask follow-up questions based on your answer.
    
- Mix conceptual questions and differences.
    
- Correct your answer and give you a model viva response.
    

**Choose your viva practice**

Select the format you'd like to start with.

Full syllabus – mixed questions

Swift coding and optional binding

Differences between concepts and features

Practical implementation questions

**Difficulty**

Basic – definitions and fundamentals

Moderate – typical university viva

Difficult – tricky follow-ups and code analysis

Start viva