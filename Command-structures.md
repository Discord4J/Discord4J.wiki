## Basic bot command structure

This page is somewhat of a follow on from the [[Basic bot]] page. Full code will can be seen below but will demonstrate a number of basic command systems that could be used. Note that this is a pretty diverse topic and many more implementations exist using other concepts such as annotations etc, this page is just a few examples to get you started. Listed from basic to most complex.

---

## Handling input

There are a variety of ways to effectively handle input, the simplest is to "tokenize" the message a user inputs, check it for a prefix, check the "command" associated with it and then pass the args, if any, to a function to handle that input. Note that the rest of the bot is the same as the code examples in [[Basic bot]]

### With string splitting and switching

CommandHandler.java (Drop in replacement for the basic one)
```java
public class CommandHandler {

    @EventSubscriber
    public void onMessageReceived(MessageReceivedEvent event){

        // Note for error handling, you'll probably want to log failed commands with a logger or sout
        // In most cases it's not advised to annoy the user with a reply incase they didn't intend to trigger a
        // command anyway, such as a user typing ?notacommand, the bot should not say "notacommand" doesn't exist in
        // most situations. It's partially good practise and partially developer preference

        // Given a message "/test arg1 arg2", argArray will contain ["/test", "arg1", "arg"]
        String[] argArray = event.getMessage().getContent().split(" ");

        // First ensure at least the command and prefix is present, the arg length can be handled by your command func
        if(argArray.length == 0)
            return;

        // Check if the first arg (the command) starts with the prefix defined in the utils class
        if(!argArray[0].startsWith(BotUtils.BOT_PREFIX))
            return;

        // Extract the "command" part of the first arg out by just ditching the first character
        String commandStr = argArray[0].substring(1);

        // Load the rest of the args in the array into a List for safer access
        List<String> argsList = new ArrayList<>(Arrays.asList(argArray));
        argsList.remove(0); // Remove the command

        // Begin the switch to handle the string to command mappings. It's likely wise to pass the whole event or
        // some part (IChannel) to the command handling it
        switch (commandStr) {

            case "test":
                testCommand(event, argsList);
                break;

        }
    }


    private void testCommand(MessageReceivedEvent event, List<String> args){

        BotUtils.sendMesasge(event.getChannel(), "You ran the test command with args: " + args);

    }

}
```

The above code will produce the following output:
![Example of output](http://i.imgur.com/SIjDDEm.png)

More commands can be added by adding more switch cases

### With regex

---

## Handling commands

This section will use string splitting to get the prefix, command and args as it's the simplest.

### Switch or if statement

This is the most basic command structure and whilst it's fast and easy to get going, it's not easily extendable or maintainable. So if you intend to use a system of many (>10) commands it's advised to see another route

See above for a switch example.


### Map of commands using an arbitrary command interface

---

