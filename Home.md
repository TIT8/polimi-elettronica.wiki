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
This repository is the Hugo-based version of [valerionew](https://github.com/valerionew/triennale-electronics-polimi)'s repository. While the content is the same, there are some differences in how you can contribute to it compared to valerionew's repository. The structure of this wiki is the same as the README of valerionew's repository, so thanks [valerionew](https://github.com/valerionew).

In this wiki, you'll discover the instructions for contributing to this project. Are you here to add your notes? If so, please read below, and thank you once again!

<br>

## Type of notes
In this repo, there are two types of resources:

1. Files
2. External content (links)

Files can include items such as notes, forms, and diagrams. They are typically included as files when the author hasn't already made them available on the internet through their own space. 
On the other hand, external content refers to resources published by the author elsewhere and linked within the HTML page. External content can also be included as "mirror" files in case the original source becomes unavailable. 
**While it's always preferable to use the original source as the primary link, it's advised to save the files as mirrors.**

The collection's files must be made available under open licenses. The repository's default license is Creative Commons BY-NC-SA 4.0, which applies unless otherwise specified and except for mirror files.

<br>

### General Instructions

To contribute to the collection, you'll need a GitHub account. You'll have to create a **fork** of this repository, which is your editable personal copy. Once you've added your contribution, you'll need to create a **pull request** so that I can incorporate your changes into the main repository, from which the visible online page is generated.

1. Fork the project. This will create your personal copy of this repository that you can modify.

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/fork.jpg|alt=fork]]

2. If you have files to add, use drag & drop: navigate to the course's subfolder and drag the files. You'll be asked to create a **commit**, which is the term for individual elementary changes to files in Git. Remember to give it a meaningful name! For more information, see [the section on files](#adding-your-own-file-to-the-collection).  

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/upload-commit.jpg|alt=commit]]

3. Now you need to add a link to the resource so that others can find it. To do this, you'll need to add a link in the `index.html` file. Open the file and click the edit icon.  

   [[https://github.com/TIT8/polimi-elettronica/blob/master/readme-media/file-edit.jpg|alt=edit]]  

   Find the section related to the course and add a line like:
   ```
   <li>Notes by <i>Mario Rossi</i> - <a href="1/Chemistry/rossi-chemistry.pdf" download>Download</a></li>
   ```
   Or:
   ```
   <li>Formulary by <i>Mario Rossi</i> - <a href="https://external-link.com/resource">Direct Link</a> - <a href="1/Chemistry/formulary.pdf" download>Mirror</a></li>
   ```
   Including a brief description and one or more links. If you're linking to an external resource, remember to include the asterisk that identifies such resources: `<b> (*) </b>`.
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