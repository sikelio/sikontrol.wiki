## From release page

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
By default the `.msi` installer will install the app in `Program Files` on the other side the `.exe` installer will install it in `%localappdata%`
```shell
# MSI installer
$ cd ./src-tauri/target/release/bundle/msi

# EXE installer
$ cd ./src-tauri/target/release/bundle/nsis
```
And then just double click on the installer

## Installer guide

### MSI Installer image guide
![image](https://github.com/sikelio/sikontrol/assets/40485515/12651577-64d9-48b8-b730-a585bff001c4)
![image](https://github.com/sikelio/sikontrol/assets/40485515/1ec26841-a726-4ab6-a26b-2f4f136bf0ca)
![image](https://github.com/sikelio/sikontrol/assets/40485515/ee16ecd3-e341-4484-abd4-cf15c17886f8)
![image](https://github.com/sikelio/sikontrol/assets/40485515/52f2cd69-e096-4252-80ee-5f2c43971374)

### EXE Installer image guide
![image](https://github.com/sikelio/sikontrol/assets/40485515/e0ad122d-72c9-44a2-bbfd-c8a5f75fa62a)
![image](https://github.com/sikelio/sikontrol/assets/40485515/99f31f42-295f-4655-9386-89c9f2be57a9)
![image](https://github.com/sikelio/sikontrol/assets/40485515/bfb08f5b-498d-4d65-b94d-5c437f727050)
![image](https://github.com/sikelio/sikontrol/assets/40485515/fe4fd5d0-ef75-421f-b41a-682de13a3721)
![image](https://github.com/sikelio/sikontrol/assets/40485515/bff9940d-f300-420e-8467-a609d035094e)
