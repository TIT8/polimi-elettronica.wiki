## Prerequisites

You need to read the [basis on adding new notes](https://github.com/TIT8/polimi-elettronica/wiki/How-to-add-new-notes)

<br>

## Instruction (we are on your fork of this repo)

1. Create a folder in the subject you want to contribute (in the [static folder](https://github.com/TIT8/polimi-elettronica/tree/master/static)).

2. Within that folder add your notes (via drag and drop, _add file_ button or clone-add-push on your local machine).

3. Now go on the file **_index.md** and make changes similar as explained from point 3 in the [principal wiki page](https://github.com/TIT8/polimi-elettronica/wiki/How-to-add-new-notes#how-to-make-the-pull-request).

4. In the section of the file where you want to add the new folder, you have to put a link to the folder with a Markdown code like below:

    ```
    ### Subject_name
    
    * Notes by _Mario Rossi_ - [Folder](https://github.com/TIT8/polimi-elettronica/tree/master/static/YEAR/SUBJECT/YOUR_FOLDER/)
    ```

    changing YEAR, SUBJECT and YOUR_FOLDER accordingly with your intent. [Here](https://github.com/TIT8/polimi-elettronica/tree/master/static/1/Informatica/TemiDEsameRisolti) an example.

    **NOTE: YOU HAVE TO CREATE ALSO THE SUBJECT FOLDER IF DOES NOT EXIST ALREADY** (not on all subject we have notes, 
unfortunately)

5. Commit and push to your fork branch and then make the pull request to this repo (and if you want, you can [test your changes](https://github.com/TIT8/polimi-elettronica/wiki/Testing-changes)).

<br>

## ZIP folder

If your folder is a zip file, it is treated as a single file. So the [principal wiki page](https://github.com/TIT8/polimi-elettronica/wiki/How-to-add-new-notes#how-to-make-the-pull-request) will give you hints, just use, in the **_index.md**, the `.zip` extensions at the end of the file name instead of `.pdf` obviously. 