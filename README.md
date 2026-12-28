import SwiftUI

struct ContentView: View {
    var body: some View {
        VStack {
            Text("Hello, World!")
                .font(.largeTitle)
                .bold()

            Button("Click Me") {
                print("Welcome to my iOS app!")
            }
        }
        .padding()
    }
}


