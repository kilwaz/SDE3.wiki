### Page Index

- [First Time Loading SDE](#first-time-loading-sde)
- [Creating a new program](#creating-a-new-program)
- [Renaming a program](#renaming-a-program)
- [Creating a LogicNode](#creating-a-logicnode)
- [Renaming a Node](#renaming-a-node)
- [Setting the start node](#setting-the-start-node)
- [Running the program](#running-the-program)

### First Time Loading SDE

![Initial starting SDE screen](https://i.imgur.com/r9VK2LS.png?1)

### Creating a new program

To create a new program right click in the programs list and select 'New Program'.

![Creating a new program](https://i.imgur.com/1cglAxR.png?1)

The new program is added to the list.

![Finished result of new program](https://i.imgur.com/Cl5ajA4.png?1)

### Renaming a program

Double left click the program name you want to rename and enter in the new name, afterward press enter to set the new name.

![Renaming a program](https://i.imgur.com/I6QTkw1.png?1)

![Finished renaming the program](https://i.imgur.com/l7fAJ0p.png?1)

### Creating a LogicNode

Make sure the program you want to edit is selected and then right click within the area of the Flow tab.

![Right click flow for create node menu](https://i.imgur.com/07ljQSy.png?1)

The new node appears within the flow.

![New node created](https://i.imgur.com/8MmTLSj.png?1)

Left click on the 'New LoginNode' rectangle within the flow tab to open up the editor for this node.

![Clicking the new node](https://i.imgur.com/rmZJp0i.png?1)

Some default code is created when you create the LogicNode.

    public void function() {
        log.info("Sample code");
    }

### Renaming a Node

A node can be renamed by 

![Selecting the name field](https://i.imgur.com/roUXOwp.png?1)

After you have entered a new name press enter to save the name, the node will be updated on the flow display.

![Finished renamed field](https://i.imgur.com/I17MA8Z.png?1)

### Setting the start node

A start node must be set in order for a program to run.  A start node will be the first node that is run when the application is started.  

![Right click node menu](https://i.imgur.com/4RUUIVm.png?1)

An arrow will show you where the program will start from when it is run.

![Finished start node](https://i.imgur.com/Sdfkm6C.png?1)

### Running the program

To run a program simple press the 'Play' button on the Toolbar.  The program will run and the output "Sample Code" will have been printed to the log.  In order to see this we need to open the log.

To open the log go to File and click on log.  Alternatively you can press Ctrl+L

![Opening the log](https://i.imgur.com/fCOityL.png?1)

When the log opens you should get a new window which looks something like this.

![Initial log view](https://i.imgur.com/b8B1YwE.png?1)

The log is split up into different loggers.  We want to find the log which correspond with our node.  Click on the log called "First Node".  The hash number here refers to the ID of the node and the number in brackets at the end of the name is the number of log messages.

After selecting the log we see the output we were expecting.

![Selecting the log we want to view](https://i.imgur.com/HCGMrPh.png?1)
