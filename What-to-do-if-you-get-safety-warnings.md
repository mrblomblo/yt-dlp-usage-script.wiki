If you have come here; you have probably gotten warned by SmartScreen when trying to download or run *run.bat*. Don't worry, it's safe. You can look through all the code if you don't trust my Easy Usage Script or YT-DLP as they're both open source.

If you've used [version 1](https://www.youtube.com/watch?v=HpAnrQbZoC4) previously, and are wondering why that one didn't give you a warning. It's because you made the batch file yourself (with my code), while the new version(s) are batch files that _I_ have created.

You may encounter these warnings again after every update of *run.bat* and *update.bat*.

_Obligatory safety warning:_ **Please make sure that you trust programs before running them, there is a reason that these warnings exist! If you are unsure of if a program is trusted or safe to run; please search its name, and check what the general consensus is. 
If you're still unsure, or if you want to make sure that it's safe, you can use something like [VirusTotal](https://www.virustotal.com/gui/home/upload) _(I am not affiliated or sponsored by them)_. Note that these types of sites tend to give a few false positives. If the program is open source (like this project); you can check the source code, or ask a trusted person to do so.**

Here is v2.9.1 of *run.bat* on VirusTotal. If you don't trust me; upload the one that you downloaded. ([VirusTotal analysis of v2.9.1](https://www.virustotal.com/gui/file/b158477e5d6235433c63128e5296094042e81da48dd22c450fa644225c60a1a1))

![{95FEE95D-D4B7-4B82-99F6-A452FBD92309}](https://github.com/user-attachments/assets/ec0045be-cbd5-4eb1-b30e-b20a4506af98)

Here is v2.1 of *update.bat* on VirusTotal. If you don't trust me; upload the one that you downloaded. ([VirusTotal analysis of v2.1](https://www.virustotal.com/gui/file/07558723c5c019ee5d09ea4f1cbabcdb22ea6dd160bda505dae8b791dd0d7dfe))

![{272A3FAF-FEEB-4B08-B04E-74DF2A6FBC10}](https://github.com/user-attachments/assets/e976dccc-a9ff-477f-b621-7752b824f07e)


# How to skip or remove the warning(s)
There are different types of warnings that you may encounter, but here are the ones that I encountered:

## “run.bat isn't commonly downloaded”

Fix - Right-click the file or press the three dots, then press *Keep*.

<img width="409" alt="“run.bat isn't commonly downloaded”" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/614407ba-f77d-4cb5-a5e5-7abed8d08a27">

## “Make sure you trust run.bat before you open it”

Fix - Press *Show more*, then press *Keep anyway*.

<img width="409" alt="“Make sure you trust run.bat before you open it”" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/71aca22b-7639-4bd2-952b-06749f56c893">

## “Windows protected your PC”

Fix - Press *More info*, then press *Run anyway*. This fix may not be permanent (for that file), if it comes back; check the next problem/fix.

<img width="409" alt="“Windows protected your PC”" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/fc6f69e8-f07f-41c0-91b0-e61af1242bc2">

## “Windows protected your PC” (previous warning)

Fix - Go to the file's properties, then make sure that *Unblock* (1) is checked, then press *Apply* (2).

<img width="170" alt="Open properties tab" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/c92275ec-026b-411e-8197-ae7676ff379d">
<img width="239" alt="Unblock from SmartScreen" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/9a699c24-7d35-4011-8e2d-172cbf6e291c">

## McAfee - “We just stopped a threat”

Fix - Follow the instructions below:
1. Open the McAfee security software.
2. In the menu on the left, click My protection.
3. In the "Protect your computer" section, click "Real-time Scan".
4. In the Excluded Files section, click Add File.
5. Find and select the file being blocked (likely run.bat).
6. Repeat the process for update.bat and the .exe files if necessary.

<img width="409" alt="McAfee - “We just stopped a threat”" src="https://github.com/user-attachments/assets/246f72c7-3e86-4db8-990a-1fdcd7ab0c6e">

*A big thanks to [**Z.N Gaming**](https://www.youtube.com/@z.ngaming2681) for discovering this along with providing the image used!*

## If you encounter another warning
Please create an [Issue](https://github.com/mrblomblo/yt-dlp-usage-script/issues/new) with the steps needed to recreate them so that I can update this page.