## Requirements

The Zone-Protect plugin requires a few things to start development, these tools are typical for development of any plugin, so if your used to Java development then you probably already have these. 

All of the suggested downloads are compatible with Windows, MacOS and Linux

### Java Development Kit (JDK)

As the time of writing, Zone-Protect requires at least JDK 16, however please check the ``<java.version>`` tag in the [pom.xml](https://github.com/mosemister/Zone-protect/blob/master/pom.xml) for the current minimum version. Any JDK will work, here is a link of the common ones, you just need one of these. 

- [Oracle](https://www.oracle.com/java/technologies/javase/jdk16-archive-downloads.html)
- [AdoptOpenJDK](https://adoptopenjdk.net/) -> Hotspot or OpenJ9 are fine to use

### Intergrated Development Enviroment (IDE)

A Intergrated Development Enviroment is a tool used to help program, giving suggestions and allow you to build the .jar file in a single click. Its not required but its so useful that your only making it harder for yourself if you don't use one. 

While there are many to choose from, Zone-Protect is made using ``Intellij Idea`` and we provide a few tools in Zone-Protect which hook into Intellij Idea to make it even more useful, such as already pre-defined tools to build the plugin without the need for a command line or finding the right button to click as well as the ability to get more suggestions specific to ``zone-protect``.

Here are the IDE's I would recommend, however I would highly recommend ``Intellij Idea`` over all of them.

- [Intellij Idea](https://www.jetbrains.com/idea/) -> The community edition is fine to use, if you have the pro edition then good for you
- [Eclipse](https://www.eclipse.org/downloads/) -> Make sure you download the JRE/JDK edition
- [VSCode](https://code.visualstudio.com/docs/languages/java) -> Make sure you download the Java pack

### Git

This is optional, but highly recommended as it links directly into your IDE (normally) and it allows you to interact with Github and/or your preffered Git enviroment. 

- [Git](https://git-scm.com/downloads)

## Contributing

1. Create a issue (if not already there) on the [issues page](https://github.com/mosemister/Zone-protect/issues)
2. Fill out your feature request / bug report

if you wish to develop, then following the rest of the steps

Please don't focus on a issue that does not have a project assigned to it as these may not be in scope. If your issue has just been set, please wait for a project to be assigned to it. It maybe rejected or asked for futher comments.

3. Fork the project (top left ``Fork``)
4. Make your modifications to your fork
5. PR your forked branch to this project's master branch
6. Await for your changes to be reviewed
7. Fix changes from review
8. Repeat from point 6
9. Await merge into master

## Getting Started

Assuming you have the required programs above, then we can get started. Find the tutorial for your IDE, if your IDE isn't listed then use ``Command-Line``

### Intellij idea

Intellij Idea is the IDE we recommend as its the one used to develop zone-protect and gives more options for you if you require. 

1. Optional - Close the project currently open (if there is one)
2. Click ``Get from VCS``
3. Ensure ``version control:`` is set to Git
4. Ensure ``Directory:`` is a folder you want the zone-protect project to be
5. Enter ``https://github.com/mosemister/Zone-protect.git`` into the ``URL:`` input (If you have forked the project, use its clone URL)
6. Click next
7. Wait for the Maven project to setup (shown in the bottom right corner)

#### Setting up more suggestions

Suggestions will tell Intellij to highlight mistakes you maybe making or just tells you on bad practise you maybe doing. While it doesn't cover everything, it does cover enough to make you think "is this right?". If you choose not to use it thats fine as most suggestions won't be picked up by the PR review, but some will, so its better to have it then not. 

1. Click ``File``
2. Click ``Settings``
3. Click ``Editor``
4. Click ``Inspections``
5. Ensure the dropdown menu at the top has ``Zone-protect`` selected
6. Click ``Apply``

#### Setting up formatting

Formatting should be picked up in the PR part of the process so it is highly recommended that you use this as well as the ``format on save`` shown in the [Marco tutorial](https://www.jetbrains.com/help/idea/using-macros-in-the-editor.html)

1. Click ``File``
2. Click ``Settings``
3. Click ``Editor``
4. Click ``Code Style``
5. Ensure the ``Scheme:`` is on ``Project``
6. Click ``Apply``

#### Building the .jar file
 
1. At the top of Intellij, you should see a green play button
2. Next to the green play button, there is a dropdown menu
3. Ensure ``Build Plugin`` is select
4. Select the green play button
5. Plugin file will be in ``./build/libs/`` (you can right click -> open in -> \< your operating systems file exploror \>)

### Eclipse 

TODO

### VSCode

TODO

### Command-Line

The command line method works for any IDE, however this tutorial is so generic that you will only get the basics, this also assumes that your confortable with the command line to your operating system, while there isn't a lot of operating system specific actions, there are some.

There is a additional download required for command-line usage

[Maven](https://maven.apache.org/download.cgi)

1. Open your command line enviroment (Windows = CMD, MacOS/Linux = Terminal)
2. Go to a folder where you want the project (typically this is the ``cd`` command)
3. run the command ``git clone https://github.com/mosemister/Zone-protect.git`` (if you have forked this project, use its clone URL)
4. Ensure that a new folder is created with the project files (this can be done outside the command line)
5. Open your command line to the newly created folder of ``zone-protect``
6. Run the following command ``mvn clean package`` 
7. Go to the folder ``/zone-protect/build/libs/`` and check that the .jar was created (this can be done outside the command line)

