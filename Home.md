# Welcome to the polimi-elettronica wiki!
### Thanks to contributing at it!

<br>

## Table of content
- [Description](#description)
- [Type of notes](#type-of-notes)
- [General Instructions](#general-instructions)
- [Adding Your Own File to the Collection](#adding-your-own-file-to-the-collection)

<br>

## Description
**This repository is the Hugo-based version of [valerionew](https://github.com/valerionew/triennale-electronics-polimi)'s repository**. While the content is the same, there are some differences in how you can contribute to it compared to valerionew's repository. The structure of this wiki is the same as the README of valerionew's repository, so thanks [valerionew](https://github.com/valerionew).

In this wiki, you'll discover the instructions for contributing to this project. Are you here to add your notes? If so, please read below, and thank you once again!

<br>

## Type of notes
Within this repository, you'll encounter two categories of resources:

Files
External content (links)
Files encompass items such as notes, forms, and diagrams. They are usually included as files when the author hasn't already made them accessible on the internet through their personal platform. Conversely, external content pertains to resources published by the author elsewhere and linked within the HTML page. External content can also be included as "mirror" files in case the original source becomes inaccessible. 
**While prioritizing the original source as the primary link is recommended, it's advisable to keep files as mirrors.**

All files in this collection need to be released under open licenses. The repository's default license is Creative Commons BY-NC-SA 4.0, which is applicable unless stated otherwise, except for mirror files.

<br>

### General Instructions

In order to contribute to the collection, you will require a GitHub account. The process involves creating a **fork** of this repository, which results in your own editable personal copy. After you've made your contribution, it's necessary to initiate a **pull request**. This enables me to integrate your modifications into the main repository, which in turn generates the visible online page.

1. Create a fork of the project. This action will generate your individual copy of this repository, which you can then make modifications to:

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/fork.jpg|alt=fork]]

2. If you have files to include, employ the drag-and-drop method: navigate to the subfolder related to the course and drag the files into the **/static** folder. Subsequently, you'll be prompted to make a **commit**, which refers to individual basic changes made to files within Git. Don't forget to provide it with a descriptive name! For additional insights, refer to [the section on files](#adding-your-own-file-to-the-collection).

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/upload-commit.jpg|alt=commit]]

3. Next, you'll need to incorporate a link to the resource to ensure others can easily access it. To achieve this, you should insert a link within the **_index.md** file located in the ==/content== folder. Begin by opening the file and clicking on the edit icon.

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/file-edit.jpg|alt=edit]]  

   Find the section related to the course and add a line like:
   ```
   * Notes by _Mario Rossi_ - [Download](1/Chemistry/rossi-chemistry.pdf)
   ```
   Or:
   ```
   * Formulary by _Mario Rossi_ - [Direct Link](https://external-link.com/resource) - [Mirror](1/Chemistry/formulary.pdf])
   ```
   Including a brief description and one or more links. If you're linking to an external resource, remember to include the asterisk that identifies such resources: `**(\*)**`.
   Proceed to make the **commit** exactly as described above, ensuring you use a meaningful name!
4. Once you've finished adding changes, it's time to create a pull request. This notifies me that your additions are awaiting review, and I can integrate them into the page. Open the main repository and start a pull request.  

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/pull-request.jpg|alt=pull]]  

   Here, you'll select "Compare across forks" and choose your fork as the _head repository_.  

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/compare.jpg|alt=compare]]  

   At this point, you can review your changes and proceed to open the pull request. The proposed changes will be checked, reviewed, and added to the main repository. After a few minutes, they will be available on the page: https://github.com/TIT8/polimi-elettronica/

<br>

### Adding Your Own File to the Collection

If possible, **include the license in the file**, preferably on the first page. If you're unsure which license to use, you can use [the default](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en), with the statement "Released under Creative Commons CC-BY-NC-SA-4.0" along with a link to the license: https://creativecommons.org/licenses/by-nc-sa/4.0/deed.en. If you can't insert it into the file, explicitly state the license in the **pull request**.

The file's name should be something like `courseAuthor.pdf` or `courseFormularyAuthor.pdf`. If your contribution consists of multiple files, consider **creating a subfolder within the course's folder**.

<br>

# Report Copyright Violation:

[![Copyright violation](https://img.shields.io/badge/copyright-violation-red?style=flat)](https://github.com/valerionew/triennale-electronics-polimi/issues/new?assignees=&labels=Copyright&template=report-copyright-violation.md)

https://github.com/TIT8/polimi-elettronica/issues/new?assignees=&labels=Copyright&template=report-copyright-violation.md