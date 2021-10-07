## Constants for Screen Size
[Sizes for All Devices](https://developer.apple.com/design/human-interface-guidelines/ios/visual-design/adaptivity-and-layout/)
<br>
Device Width:

`UIScreen.main.bounds.width`

Device Height:

`UIScreen.main.bounds.height`

***

## Force an App into Light/Dark mode, SwiftUI
This is handy if you just want to design for one interface, rather than having to take into account both system light/dark modes.
In your __App.swift file (the base one that is created when the project is created), add a `.environment` property to ContentView call, like so:

```
import SwiftUI

@main
struct InventoryApp: App {
    let persistenceController = PersistenceController.shared

    var body: some Scene {
        WindowGroup {
            ContentView()
                .environment(\.managedObjectContext, persistenceController.container.viewContext)
                .environment(\.colorScheme, .light)
        }
    }
}
```
This sets the app-wide theme to Light.

***

## Navigation View (with Title and Top Right button)
![Screen Shot 2021-08-31 at 10 00 24 PM](https://user-images.githubusercontent.com/17054668/131609902-79b931fe-a19d-4067-bfe1-c768ba393d4e.png)
```
var body: some View {
    NavigationView {
        List {
            ClientsListRowView(clientName: "Client1")
            ClientsListRowView(clientName: "Client2")
            ClientsListRowView(clientName: "Client3")
        }.navigationBarTitle("All Clients")
        .toolbar(content: {
            Button("Add") {
                print("Add tapped")
            }
        })
    }
        
}
```
***
## Custom Alert
https://www.youtube.com/watch?v=sOoFBB0VVKI