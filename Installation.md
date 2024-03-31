## With installer from release page

Coming soon

## From source

Clone the project and enter in the folder
```shell
$ git clone https://github.com/sikelio/sikontrol
$ cd sikontrol
```

Install the NPM dependencies
```
$ yarn install
```

Build the project and wait of the success message (it can take some time depending on your computer)
```shell
$ yarn tauri build
```

Go to the output directory, you have the between a `.exe` or `.msi` installer, chose the one you feel comfortable with.
```shell
# MSI installer
$ cd ./src-tauri/target/release/bundle/msi

# EXE installer
$ cd ./src-tauri/target/release/bundle/nsis
```
And then just double click on the installer