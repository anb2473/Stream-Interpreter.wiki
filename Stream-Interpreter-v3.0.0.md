# Stream Interpreter v3.0.0

The 3.0.0 release of the interpreter has a full reconstruction of the compiler to the Rust language. As such, here are all the updated instructions for installation.

**NOTE:** If you have windows, you should be able to go to our release and download our installer. If that does not work, please read our manual installation instructions.

**ALSO:** We also have raw EXE files which you can download. However, if you have an unsupported OS, you will have to manually install our project.

1. Download our program files.
2. Find the Stream directory. The rest of these instructions will target the Stream directory, you can delete all the other files.
3. Copy the path to the Stream directory.
4. Install cargo, the instructions to install it can be found at https://doc.rust-lang.org/cargo/getting-started/installation.html.
5. From there, open your terminal. Run the command `cd C:\path\to\Stream`.
6. Now run `cargo build`.
7. Go back into the Stream directory. There should be a target directory now, open that and then open the release directory.
8. Navigate to the `.exe` or `Application` file. Move that file out of the release and target directories, and make sure it is in the Stream directory.
9. Next, install python at https://www.python.org/downloads/.
10. Once downloaded, restart your terminal and type `pip install pyinstaller`, and then `pyinstaller --onefile C:\path\to\compiler.py`. (compiler.py should be in the Stream directory)
11. Once you run pyinstaller, you should see a dist folder, and inside that you should see a `.exe` or `Application` file. Move that file outside the dist file into the same directory as the other `.exe` file.
12. Now, in windows open your start menu by pressing the windows key and search for "Edit environment variables for your account." 
13. Once open, there should be a top scrollable area, scroll down to the `Path` variable, and double click.
14. This should open a pop up window. Press `New` in the right, and paste in the path to your Stream directory. Now press Ok and close the application.
15. Now, you can go to the Stream directory and rename the two `.exe` files to easy to remember names, and simply type their names without the `.exe` in your powershell and they will automatically execute.