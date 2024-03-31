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

### MSI Installer guide (image only)
![image](https://github.com/sikelio/sikontrol/assets/40485515/12651577-64d9-48b8-b730-a585bff001c4)
![image](https://github.com/sikelio/sikontrol/assets/40485515/1ec26841-a726-4ab6-a26b-2f4f136bf0ca)
![image](https://github.com/sikelio/sikontrol/assets/40485515/ee16ecd3-e341-4484-abd4-cf15c17886f8)
![image](https://github.com/sikelio/sikontrol/assets/40485515/52f2cd69-e096-4252-80ee-5f2c43971374)
