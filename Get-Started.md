## Get Started

### Install Navand's Command-Line Tool

To get started, install Navand's command-line tool first:

```
dart pub global activate navand
```

To learn more about Navand's command-line tool, run:

```
navand --help
```

### Set Up Your App

Head to the directory in which you want to set up your application and run:

```
navand create my_first_navand_app
```

**NOTE:** You should pass just the app name to `navand create`. Arguments like
`path/to/my_new_navand_app` are not supported.

### Serve Your App

After setting up your project is done, head to your app's directory:

```
cd my_first_navand_app
```

And serve it:

```
webdev serve
```

**NOTE:** Activate `webdev` globally if you haven't already.

```
dart pub global activate webdev
```

### Build Your App

To build your app, run:

```
webdev build
```

The output can be found in `build/`.