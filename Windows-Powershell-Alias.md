# Creating a Windows Powershell Function

In Windows Powershell, one can define an 'alias' similar to that of an 'alias' in Linux. However, when it comes to creating an 'alias' that allows for SSH logging in Windows Powershell, a user must define a 'function' instead.

## 1. Open Windows Poweshell

- Press Windows Key + R
- Type the following in the 'run' application that opened:

```console
powershell
```

- Press enter

## 2. Creating a Profile

In the opened powershell, enter the following code:

```console
New-Item -Type file -Path $Profile -Force
```

This will create a loadable profile

## 3. Editing the Profile

In the same opened powershell, enter the following code:

```console
notepad $Profile
```

This will opened an empty notepade

## 4. Creating the Function

In the *notepad*, you can type functions like so:

```notepad
function <write name> {the actual function code}
```

So, for logging into **Zeus**, **Atlas** and **Office Computers**

```notepad
function zeus { ssh "zeus_username@zeus.technion.ac.il" }

function atlas { ssh "atlas_username@tech-ui02.hep.technion.ac.il" }

function office { ssh "office_username@office_ip_address" }
```

## 5. Save Profile & Reloading Powershell

- Once you have finished editing the notepad, save it and then close it.

- Type in the following code in the open powershell:

```console
& $profile
```

## Error: "...Cannot be loaded because running scrips is disabled on this system"

If you receive this error, then you will need to perform the following instructions to allow for profile loading.

1. Open Powershell by selecting "Run as Administrator"

    <img src=https://www.sharepointdiary.com/wp-content/uploads/2014/03/PowerShell-Run-as-Administrator.png>

2. Set the execution policy with the following command:

    ```console
    Set-ExectutionPolicy RemoteSigned
    ```

3. Type `Y` when prompted
