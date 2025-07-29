## How to see error messages
1. Right-click *run.bat* and select *Edit*

<img width="240" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/ca06780e-87d8-4bb4-9434-16cdaf400541">

2. Select *Edit*, then select *Replace*

<img width="240" src="https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/66867dc6-5f95-40ea-8820-c8904a10d915">

3. In the top window type *cls*, and in the bottom window type a space (highlighted in the image for clarity), then press *Replace all*

![image](https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/ce6222f4-fb7f-44f1-86f9-0a71565c492d)

4. Click back on the code and save (Ctrl+S) the file

**Pro-tip: Keep notepad open so you can undo (Ctrl+Z) the changes and disable “debug mode”! (Don't forget to (Ctrl+S) save it)**

Now you can run the file like normal, but with “debug mode” enabled.

It'll look like the photo below, where it doesn't clear the lines after receiving an input or showing an output. There (circled in red) you can see any errors from YT-DLP.

![image](https://github.com/mrblomblo/yt-dlp-usage-script/assets/63555404/6986094f-4daa-4716-9b5c-1bb45f827cf5)

---

## Error Messages and Problems & Possible Fixes

### 403 Forbidden
Possible fix  1 (From [#13](https://github.com/mrblomblo/yt-dlp-usage-script/issues/13)):
1. Download [*update.bat*](https://github.com/mrblomblo/yt-dlp-usage-script?tab=readme-ov-file#updates)
2. Update YT-DLP

It should now be working. If it isn't, then you can try updating *run.bat* and *VARS.txt* as well, but I doubt that would make any difference.