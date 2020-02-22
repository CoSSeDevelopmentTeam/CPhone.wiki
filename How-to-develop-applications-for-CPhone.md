To develop applications for CPhone, you can take follow procedures below.

# Creating development environment
## 1.Clone this repository
First, you have to clone this repository so that you can resolve dependencies.  
  
## 2.Run "mvn install"
As this project is used Maven, also you can create an environment to develop CPhone applications through Maven (or Gradle).  
Run ```mvn install``` to install this project into your local repository.

## 3.Resolve dependencies
If you have completed to install this project into your repository, you have to write follow codes to a pom.xml (or build.gradle). By doing this, you will be able to user this framework in your application.
Also, we recommend you to add [dependencies of Nukkit](https://github.com/nukkitx/nukkit) too because you will have to use Nukkit's codes.
```pom.xml
<dependencies>
    <dependency>
         <groupId>net.comorevi</groupId>
         <artifactId>CPhone</artifactId>
         <version>1.0.0</version>
    </dependency>
</dependencies>
```

# Documentation
## Modal Activity
```java
class ExampleActivity extends ModalActivity {
    public ExampleAvtivity(ApplicationManifest manifest) {
        super(manifest);
    }

    public void onCreate(Bundle bundle) {
        setTitle("Example form");
        setContent("This is a content!");
        setButton1("OK");  // up button
        setButton2("Bye"); // down button
    }

    public ReturnType onStop(Response response) {
        ModalResponse r = (ModalResponse) response;

        response.isButton1Clicked();
        response.isButton2Clicked();
        
        return ReturnType.TYPE_END;
    }
}
```

## List Activity
```java
class ExampleActivity extends ListActivity {
    public ExampleAvtivity(ApplicationManifest manifest) {
        super(manifest);
    }

    public void onCreate(Bundle bundle) {
        setTitle("Example form");
        setContent("This is a content!");

        // Handler click event when onStop() fire
        addButton(new Button("ButtonText"));

        // Handle click event with Override
        addButton(new Button("ButtonText2") {
            @Override
            public void onClick(Player player) {
                player.sendMessage("AAAA");
            }
        });
    }

    public ReturnType onStop(Response response) {
        ListResponse r = (ListResponse) response;

        switch(r.getButtonIndex()) {
            case 0: {
                System.out.println("Button 1 clicked!");
                break;
            }
        }
        
        return ReturnType.TYPE_END;
    }
}
```

## Start Activity
You can start activities from code.
```java
new ExampleActivity(manifest).start(bundle.getCPhone().getPlayer(), bundle.getStrings());
```

## ReturnType
### ReturnType.TYPE_CONTINUE
You should return this value when you start other activity in onStop().

### ReturnType.TYPE_END
You should return this value if you want to back to home after the current activity disappeared.

### ReturnType.TYPE_IGNORE
You should return this value when you don't start other activity in onStop() and dont want to back to home.