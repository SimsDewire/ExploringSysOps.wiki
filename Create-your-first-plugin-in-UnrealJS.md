In this tutorial we will show you how to extend the monitoring system by creating your own plugin in JavaScript.

The plugin behaves the same way as a javascript module in node for the exception that you should use GWorld instead of modules to export data. To be able to show your plugin in a menu that the user can instantiate it from you will have to export `GWorld.exports.getPluginActors` and return the actors as an array that you want to be able to instantiate as follows:

```
GWorld.exports.getPluginActors = function() {
    return { // This could be an array or an object that you can name the actors with
        "Plguin1": {
            actor: MyActorClass,                   // This is the class that will be instantiated
            description: "This is my first actor", // This is an description that will be shown to the user on what your plugin does
            thumbnail: "thumbnail.png"             // This is a miniatyr image of the plugin actor to show how it looks like
        },
        "Plugin2": { ... }
    }
};
```

So when you have this basic function it is time to start creating the acotr class itself. This class could be totaly customized or be using one of the premade template classes that helps you get a base of something that you can extend. For example if you would like to have a piechart but with a specific source you would extend the PieChart plugin.

```
class MyActorClass extends Plugin.extend('/Game/PieChart') {
    Properties() {
        this.DoUpdateValues/*EditAnywhere+boolean*/
    }
    RecieveBeginPlay() {
        super.RecieveBeginPlay();
        this.DoUpdateValues = true;
        this.UpdateValuesLoop();
    }
    UpdateValuesLoop() {
        if(!this.DoUpdateValues) return false;
        setTimeout(function() {
            this.UpdateValues().then(UpdateValuesLoop);
        }, 1000); // update values each second
        return true;
    }
    UpdateValues() {
        return Network.request('http://mysource.se/params')
        .then(function(response) {
            super.UpdatePiePieces(response.data.values); // Where values should be an array of numbers like: [1, 43, 134, 54, 13...]
        });
    }
}
```