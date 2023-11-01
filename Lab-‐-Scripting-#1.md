**Lab Summary:**

    Introduction to PowerShell:
-
        - PowerShell is a Microsoft scripting language.
        - It consists of a command-line and a scripting language.
        - Start PowerShell as an Administrator.

    Using Cmdlets:
-
        - PowerShell uses "Cmdlets" named according to a verb-noun standard.
        - Get-Command retrieves all available commands.
        - Example: Get-Command *file* to find file-related commands.
        - Demonstrates using Get-Filehash to get the SHA256 hash of a file.

    Checking File Existence:
-
        - Utilizes Test-Path to check if a file exists at a specific location.
        - Provides a screenshot of both a successful and unsuccessful check.

    Creating PowerShell Script:
-
        - Explains how to create a simple PowerShell script in Notepad.
        - The script in this case contains get-date.
        - The script is saved with a .ps1 extension.
        - Emphasizes the importance of specifying the correct script path.

    Automating a Task - Web Scraping:
-
        - Discusses data scraping and its applications.
        - Demonstrates how to scrape links from a website (e.g., google.com) using PowerShell.
        - Provides a script and instructions to scrape links.
        - Suggests modifying the script to scrape links from apple.com.
        - Shows how to make the script reusable with a variable.

    Running the Script Against Different Websites:
-
        - Explains how to use the modified script to scrape links from various websites.
        - Instructs to run the script with different website URLs enclosed in quotes.
        - Displays the output of the first 10 lines after running the command.

    Identifying Errors:
        - Asks to run the scraping script against other websites until an error occurs.

    Understanding Web Scraping Limitations:
        - Requests information on the error message and the possible reasons a website might prevent scraping.


Some scripts we used were:
    - Get-Filehash Script: This script utilizes the Get-Filehash cmdlet to calculate the SHA256 hash of a file.

    - Test-Path Script: This script uses the Test-Path cmdlet to check if a file exists at a specified location.

    - getdate.ps1 Script: This script contains a single command, get-date, to retrieve and display the current date and time.

    - Scraping Script (scrape.ps1): This script is designed for web scraping and extracts links from a specified website. 


In summary, this lab introduces PowerShell, basic scripting, and web scraping with PowerShell, while also encouraging students to experiment with different websites and understand the limitations of web scraping.