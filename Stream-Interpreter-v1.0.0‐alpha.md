# Stream Interpreter v1.0.0-alpha

**IMPORTANT NOTICE:** This version is no longer supported and being monitored for patches and vulnerabilities. If you are currently using this version, please consider moving to a more recent model in the v1 line up. (all v1 models are backwards compatible) Read our `SECURITY.md` file for more information on all models which are currently being maintained.

**INFORMATION:**
* Released 3/23/2025
* Pre Release (Do not use for major projects)
* This language only allows you to download source code as of now

**NOTICES:**
* Minimal type less features (use types as much as possible while using this model)
* Limited cross language features
* No compilation, this model only contains an interpreter
* No garbage collection, manually destroy objects with the `!` operator
* While statements only take Boolean variables

## Install Information
1.  **Install Python:** Download and install Python from (python.org/downloads).
2.  **Locate Compiler and Interpreter:** Find the `compiler.py` and `interpreter.py` files within the cloned repository.

### Compilation

* The Stream compiler takes a `.stream` file as input and produces a compiled file.
* Open your terminal or command prompt.
* Run the compiler using:

    ```powershell
    python "[PATH_TO_COMPILER]" "[PATH_TO_YOUR_STREAM_FILE]"
    ```

* **Important:** Remember to use `"` marks, for example:

    ```powershell
    python "C:\My Projects\Stream\compiler.py" "C:\My Projects\Stream\my program.stream"
    ```

### Interpretation

* The Stream interpreter executes the compiled file.
* After compilation, run the interpreter using:

    ```powershell
    python "[PATH_TO_INTERPRETER]" "[PATH_TO_COMPILED_FILE]" "[RETURN_TYPE]" "{}"
    ```

* **Important:** Remember to use `"` marks.
* **Note:** The `[RETURN_TYPE]` specifies the expected return type (e.g., `int`, `str`). The `{}` represents JSON parameters, which are typically empty for basic execution.

### Simplified Commands (Windows PowerShell ONLY)

To make this easier on Windows, you can add functions to your PowerShell profile:

1.  **Open your PowerShell profile:**
    * Run: `notepad $PROFILE`
    * If that doesn't work, run `New-Item -Path $PROFILE -Type File -Force` first.
2.  **Add these functions to your profile:**

    ```powershell
    function compile_stream {
        param(
            [Parameter(Mandatory=$true)]
            [string]$file
        )
        python "[PATH_TO_COMPILER]" $file
    }

    function interpret_stream {
        param(
            [Parameter(Mandatory=$true)]
            [string]$file,
            [string]$type,
            [string]$json
        )
        python "[PATH_TO_INTERPRETER]" $file $type $json
    }
    ```

    Now, you can use:

    * `compile_stream " [PATH_TO_STREAM_FILE]"`
    * `interpret_stream " [PATH_TO_COMPILED_FILE]" "[RETURN_TYPE]" "{}"`