# GitHub Registration

Everyone in the Research Group will need to register for a GitHub account. GitHub is a website that hosts code repositories. We will use GitHub to store our code and to collaborate with other researchers. GitHub is also used by many other research groups, so it is a good idea to have an account.

Additionally, GitHub offers a [Student Developer Pack](https://education.github.com/pack) that provides free access to many useful tools. We will use some of these tools in the Research Group, so it is important that you register for the Student Developer Pack.

## Registering for GitHub

1. Go to [github.com](https://github.com/) and click "Sign up" in the top right corner.
![GitHub](https://cdn.devdojo.com/images/february2021/github-home.jpg)
2. You will be then asked to enter your email. Please, use your university email address.
3. After entering your email, the password input will appear. Utilize a strong password that you will remember.
4. After entering your password, you will be asked to enter your username. Your username will be used to identify you on GitHub. It is a good idea to use your first name and last name as your username. For example, if your name is John Smith, you could use `johnsmith` as your username. Remember, your username will be visible to everyone on GitHub.
5. Then, after verifying that you are not a robot, click "Create account".

## Student Developer Pack

1. Go to [education.github.com/pack](https://education.github.com/pack) and click "Get your pack".
2. You will be asked to log in to your GitHub account. Enter your username and password and click "Sign in". If you are already logged in, you will be taken to the next step.
3. You will now need to verify your student status. Click "Verify with school-issued email". You can also click this [link](https://education.github.com/discount_requests/application) to go directly to the verification page.
![GitHub](https://www.freecodecamp.org/news/content/images/2023/07/image-62.png)
4. Select "Student" as your account type. **(This may not be an option, so ignore this step if it is not.)**
5. You will be required to fill a form. The questions in the form are as follows:

    ```text
    What e-mail address do you use for school?
    ```

    If you have a school-issued email, select (or add) it. It is important to note that these email addresses must be verified.
    
    ![studemail](https://www.freecodecamp.org/news/content/images/2023/07/image-69.png)
6. There is then a prompt for providing the name of your institution. However, this will be automattically filled in if you have a school-issued email and not editable.
7. The next question is:

    ```text
    How do you plan to use GitHub?
    ```

    As far as we are concerned, the answr appears to have no effect on the application process. We suggest writing something like "I will use GitHub to collaborate with other researchers in my Research Group."
8. Click "Continue".
9. You will then be required to provide necessary documentation. You can provide an image of your student card.

## GitKraken

You will not have access to PRO features of GitKraken unless you register for the Student Developer Pack. GitKraken is a graphical user interface (GUI) for Git. We will use GitKraken to manage our code repositories.

Note that when you have signed up for the Student Developer Pack, it can take several days for your application to be approved. You will receive an email when your application is approved. Or you can check the status of your application [here](https://education.github.com/discount_requests/application). You will see in a box on the right side of the page whether your application has been approved or not.

1. Go to the releases for [GitKraken on GitHub](https://github.com/gitkraken/gk-cli/releases/tag/v1.1.3)
2. Download the latest version of GitKraken for your operating system. Since you are using Linux, you will need to download the `.deb` file that also contains the `x86_64` architecture.
*Example: `gk_1.1.3_Linux_x86_64.deb`*
3. This will download the `.deb` file to your computer. You can find it in your Downloads folder.
4. Open the terminal and navigate to the Downloads folder.

```bash
cd Downloads
```

5. Run the following command to install GitKraken:

```bash
sudo dpkg -i gk_1.1.3_Linux_x86_64.deb
```

6. You can then run GitKraken by typing `gitkraken` in the terminal.
7. When you run GitKraken for the first time, you will be asked to log in to your GitHub account. Enter your username and password and click "Sign in". 

Congratulations! You have successfully installed GitKraken. You can now use GitKraken to manage your code repositories.