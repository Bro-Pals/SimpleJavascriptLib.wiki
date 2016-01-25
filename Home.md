Welcome to the SimpleJavascriptLib wiki!

Put the following tag in the top of your main page to include the library.

    <script src="../SimpleLibrary/BroPalsJSLib.js"></script>

In your main javascript file for the game, like `main.js`, you can make a BroPalsAPI object with

    var api = createBroPalsAPI();

Before you can get started, you need to tell the API about your `<canvas>` element.

    setCanvasInfo("myCanvasId");

Now you're ready to go!

* List of functions