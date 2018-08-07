# Coordinator pattern

## Introduction
The coordinator object is responsible for routing/navigation some flow or a part of the flow. This is helps reduce the responsibility of views and ViewControllers which have many already.

Diagram of the Coordinator pattern:

![](https://cdn-images-1.medium.com/max/1000/1*5nfF7o3WNQvTPttNsi2yEQ.png)

## Behavior

### Communication
The coordinator communicates with its child in both ways:

- it calls the child exposed API
- the child notifies the coordinator of an event.

The coordinator keeps a weak reference of the child view model. This way it can call any of its exposed methods to control the scene. 
The coordinator sets itself as the delegate of the view model. In that way when the view model needs to handle an event that its beyond its responsibility it calls the delegate(coordinator). 


### Creation
A coordinator child can be:

1. A scene. 
2. Another coordinator.

A scene is composed by a View Controller and its associated View Model. The coordinator main goal here is:

1. Create both view controller, view model and associate them.
2. Set itself as a delegate to the view model's external events.
3. Present the view controller, customizing the presentation if necessary.

When the coordinator receives an event from the view model it can create another scene and push it or it can delegate the responsibility to another coordinator. Which one to choose? This is based on your needs. 
If the new scene belongs to another flow, it's a better idea to create a new coordinator. You can also break a big flow into multiple coordinators that takes care of a connected part of the flow. Coordinators should not be a big file. If your coordinator is becoming too big, it might be a good opportunity to create a new coordinator. 

An example architecture using coordinators:

![](https://www.lucidchart.com/publicSegments/view/64e37336-8044-49f3-a78c-3d170cb3b251/image.png)

## Implementation
 The coordinator pattern removes the presenting code off the scene making them more reusable. Since the code is now inside the coordinator, this makes them highly customizable and knowing everything about the scenes it presents, so it's main purpose is not reuse. If the presentation is not customized and works in multiple flows then we can and should reuse coordinators for sure. 

A coordinator is just:

``` swift
protocol Coordinator {
  // referece to all child coordinators.
  var childCoordinators: [Coordinator] {get set}

  // starts the navigation pushing the first scene.
  func start()
}
```

The coordinator is a simple object and that is one of its great advantages.
Besides storing `childCoordinators` and `start()` function, the coordinator have weak references to:
-  the navigation provider. (UINavigationController, UITabBarController, UISplitViewController...)
-  the view model of the scenes.

One example of implementation of a coordinator is:
``` swift 
// Coordinators should always be class. They must be passed as reference.
class LoginCoordinator: Coordinator {
 var childCoordinators: [Coordinator]

// navigation provider
 private weak var navigationController: UINavigationController?

// other utilities necessary
 private var disposeBag = DisposeBag()

// reference to view models for each scene
 private weak var loginViewModel: LoginViewModel?
 private weak var profileViewModel: ProfileViewModel?

// the initializer stores the navigation provider and any other object necessary to perform start().
 init(navigation: UINavigationController) {
  navigationController = navigation
 }

// push the first scene
 func start() {
// creates view controller and view model
    let loginViewController = Storyboard.loginViewController.instantiate()
    let loginViewModel = LoginViewModel()
    
// configure scene and set itself as delegate of view model
    loginViewController.viewModel = loginViewModel
    loginViewModel
      .login
      .subscribe(onNext: {user in showUserProfile(user: user)  } , 
                 onError: { _ in handleLoginError() }
      ).disposed(by: disposeBag)

// present scene
    navigationController?.push(loginViewController, animated: true)

// store view model
    self.loginViewModel = loginViewModel
 }

// present another scene
 private func showUserProfile(user: User) {
    let profileViewController = Storyboard.profileViewController.instantiate()
    let profileViewModel = LoginViewModel(user: user)
    
    profileViewController.viewModel = profileViewModel

    navigationController?.push(loginViewController, animated: true)
    self.profileViewModel = profileViewModel
 }

// communicates with the scene
 private func handleLoginError() {
    loginViewModel?.showLoginError()
 }

// adds a child coordinator and removes it when the job is done.
 private func registerCreditCard(user: User) {
   guard let navigationController = navigationController else { return }
   let creditCardCoordinator = CreditCardCoordinator(navigation: navigationController, user: user)
   creditCardCoordinator
         .newCreditCard
         .subscribe (onNext: {newCreditCard in
                save(newCreditCard) 
                childCoordinator.remove(creditCardCoordinator) 
         })
         .disposed(by: disposeBag )
   creditCardCoordinator.start()
   childCoordinator.add(creditCartCoordinator)
 }
}
```



 