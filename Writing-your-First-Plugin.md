### Writing Plugins

To simply put it. With the Medusa API, you are interfacing with the MedusaBot Through the API. 

To setup your Plugin to allow the Medusa Bot to recognize your Plugin, we want to extend the Module Class. 

`public class Venom extends Module`
`{`

    `public Venom(int id, IMedusaAPI api)`
    `{`
        `super(id, api);`
        `setName("Venom");`

    `}`
`}`

The Module Class will want to you add 3 new Methods to your Code. 

* init() <-- Any Code you would like to execute on Plugin creation should be placed here. 
* loadCommands(IModuleCommandLoader commandLoader) <-- Loading commands should be placed here.
* getConfig() <-- To get an Instance of your Plugins Config.

After this point. You are all set to create and Write your own Plugins! More examples will come to help get you started. 

A Doc will be provided containing all the Methods and usage. 