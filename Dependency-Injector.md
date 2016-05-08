This page contains some details about the AuthMe injector used to automatically instantiate classes while satisfying their dependency.

## What it does

To instantiate a class, we need to satisfy the class' constructor parameters. Consider the `SampleCommand` class below—it requires `UserService` and `PermissionsManager`:

```java
public class SampleCommand {

  public SampleCommand(UserService userService, PermissionsManager permissionsManager) {
    // do something with the parameters
  }

}
```

To create a `SampleCommand` instance, we need to locate the instance of `UserService` and `PermissionsManager` and pass them along: 

```java
SampleCommand cmd = new SampleCommand(userService, permissionsManager);
```

As the application grows, the number of classes and their dependencies increases and we end up with large chunks of code for initializing all classes of interest.


A dependency **injector** takes care of this for us. It detects the dependencies of a class at runtime and invokes the constructor for us:

```java
AuthMeServiceInitializer initializer; // ...
SampleCommand command = initializer.newInstance(SampleCommand.class);
```

This way, we easily get an instance of the class we want and we don't have to worry about its dependencies (such as `UserService`) if we don't care about them directly.

## How it works

Classes whose dependencies can be injected are denoted with the `@Inject` (see [JSR-330 annotations](http://atinject.googlecode.com/svn/tags/1/javadoc/javax/inject/package-summary.html)). So, for example, SampleCommand can be annotated the following way:

```java
public class SampleCommand {

  @Inject
  public SampleCommand(UserService userService, PermissionsManager permissionsManager) {
    // do something with the parameters
  }

}
```

Then, when invoking `initializer.newInstance(SampleCommand.class)`, the initializer looks for `@Inject`, reads the dependencies (i.e. `UserService`, `PermissionsManager`) and supplies them. Either it has already instantiated these classes and just passes the instance on, or it will instantiate these dependencies as well, using the same principle again (find what is annotated with `@Inject` and try to supply them).

## Injection methods

There are three possibilities to instantiate a class with the AuthMe injector.

### Constructor injection
As seen above with `SampleCommand`, a constructor can be annotated with `@Inject`, telling the injector to invoke this constructor with the given dependencies. There may be multiple constructors but only one with `@Inject`. The inject constructor may have any visibility (including private).

### Field injection
Alternatively, the fields of a class that should be injected can be annotated with `@Inject`:

```java
public class SampleCommand {

  @Inject
  private UserService userService;
  @Inject
  private PermissionsManager permissionsManager;

}
```

Field injection requires that the class have a no-arguments constructor of any visibility (including private). The fields may have any visibility. There may be other fields without `@Inject`; they will simply be ignored by the injector.

### Instantiation fallback

As a fallback to make things running smoothly and avoid unnecessary empty constructors with `@Inject`, the injector also instantiates classes that have a no-arg constructor and no `@Inject` fields. :warning: Unlike the injection methods, the constructor must be public for this fallback!

### Method injection

:warning: Not supported.

## Scopes

The AuthMe injector supports two scopes. :warning: Unlike the JSR-330 standard, the scope defaults to singleton.

### Singleton

When classes are instantiated in singleton scopes, the injector keeps track of the instance and will always re-use it. You can get instances in the singleton scope using the [get(Class)](http://ci.xephi.fr/job/AuthMeReloaded/javadoc/fr/xephi/authme/initialization/AuthMeServiceInitializer.html#get-java.lang.Class-) method. In other words, invoking `initializer.get(Service.class)` multiple times will always return the same instance of the `Service` class.

### Request

The method [newInstance(Class)](http://ci.xephi.fr/job/AuthMeReloaded/javadoc/fr/xephi/authme/initialization/AuthMeServiceInitializer.html#newInstance-java.lang.Class-) creates a new instance of the given class for each call. It also does  not keep track of the instance, i.e. it creates a new instance, returns it and forgets about it. 

:warning: Note that all dependencies passed to the class are in singleton scope, e.g. calling `initializer.newInstance(SampleCommand.class)` repeatedly will always return a new instance of SampleCommand, but it will always receive the same `UserService` and `PermissionsManager` instance as dependency.



## Providing custom instances

You may want to provide some instances to the injector, e.g. classes you want to instantiate manually or certain parameter values, such as a `File` for the plugin folder. This can be done in two ways.

### Registering an instance for a class

After creating an `AuthMeServiceInitializer` instance, you can register an instance for the given class:

```java
DataSource ds = initializeDataSource();

AuthMeServiceInitializer initializer;
initializer.register(DataSource.class, ds);
initializer.register(SomeService.class, someInstance);
```

The registered instances will be passed on to any classes with such dependencies. :warning: For dependencies on interfaces, it is important to provide an instance this way because the injector cannot deal with superclasses. So e.g. DataSource, which is an interface, _must_ be provided explicitly to the initializer or it won't be able to locate a DataSource instance.

### Denote values by annotations

Instances/values can also be identified with an annotation. This is the better approach for general classes or values (e.g. config values, environment properties) and allows us to distinguish multiple implementations of the same class (e.g. `File`) even in singleton scope:

```java
@Retention(RUNTIME) // Do not forget to set retention to RUNTIME
public @interface PluginFolder {
}
```

A class which wants to get this `@PluginFolder` value as a dependency then also specifies the annotation either on the field or on the constructor parameter:

```java
public class FolderManager {
   @Inject
   @PluginFolder
   private File pluginFolder;
   
   // Or: public FolderManager(@PluginFolder file pluginFolder) { }
}
```

Register the value of the annotation with the initializer's [provide(Class, Object)](http://ci.xephi.fr/job/AuthMeReloaded/javadoc/) method:

```java
AuthMeServiceInitializer initializer;
initializer.provide(PluginFolder.class, new File("/plugins"));

FolderManager mgr = initializer.get(FolderManager.class);
```

### @Qualifier, @Named

:warning: Not supported—create a custom annotation.