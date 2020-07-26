Welcome to the interfaceBasicBuilderBasics wiki!

# Objective:
The purpose of this lab is to use the interface builder and the assistance editor to create a basic view. In this lab I will use an outlet and a button to create an action when the button is clicked. 

# [Swift](https://developer.apple.com/swift/)
Swift is a programming language for macOS, IOS, watchOS, tvOS and more. Swift is an interactive language with syntax that is concise yet expressive. 

# [Xcode](https://help.apple.com/xcode/mac/current/#/devc8c2a6be1)
Xcode is apple’s integrated development environment (IDE). It is used to build apps for apple devices. Xcode provides tools to manage the entire development workflow.


# [Ukit](https://developer.apple.com/documentation/uikit): 
I will import the UIKit which is used to construct and manage the graphical, event-driven user interface for an IOS device. It provides the window and view architecture for implementing an interface, the event handling infrastructure for delivering multi-Touch and other types of input to your app. Some additional features offered by this framework includes animation support, document support, drawing and printing support. 

[ViewController: ](https://developer.apple.com/documentation/uikit/view_controllers)
The view controllers manage the interface using view controllers and facilitate navigation around the app's content. 

The view controller consists of the button object and the label. They are both types within the UIkit framework. The UIButton is connected with the storyboard as an interface builder outlet. And the label is set as an action. 

# Function: 
The @IBOutlet font changeTittle consist of the mainLabel.text = “this app rock” which will cause the app to display “this app rocks” when the button is press

The method [viewDidLoad](https://developer.apple.com/documentation/uikit/uiviewcontroller/1621495-viewdidload) is called after the view control has loaded. This method can perform additional initialization on views, but in this lab there was no need for it.

[Click here ](https://github.com/Fran0616/interfaceBasicBuilderBasics/blob/master/interfaceBasicBuilder.py)to view source code. 

