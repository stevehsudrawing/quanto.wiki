> This page is still under writing, and files here cannot be downloaded temporarily.

> **Readers will be considered skilled in [writing Rainmeter skins](https://docs.rainmeter.net/manual/).**

# What's Add-on

Quanto Add-ons is an extension of Quanto that allows users to create their own widgets based on the look and feel of Quanto.

To create an Add-on, you first need to understand the Add-on file structure and details.

A demonstration Add-on is prepared here.

||Name|Version|For Quanto|Description||
|-|-|-|-|-|-|
|<img width="32" src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/8b48b9d8-ed97-49dd-a7a4-3b133a771840">|Sample|0.0.1|1.31.X|This is a sample add-on, which showcases the specification.|⬇️|

## A possible directory tree

* 📁 Addons
   * [📁 ***Sample*** (Add-on folder name)](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#add-on-folder-name)
      * [📁 ***@***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#--resources-folder)
         * 📁 (Any folder)
            * 📄 (Any files)
         * [📁 ***Language***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#language--language-folder)
            * [📄 ***en-us.inc***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#en-usinc--english-language-file)
            * [📄 ***Global.inc***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#globalinc--global-language-file)
            * [📄 (Any language code).inc](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#other-language-files)
         * [📁 ***Pages***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#pages--pages-folder)
            * [📄 ***AddSkins_11.inc***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#addskins_11inc--configuration-on-page-1-of-add-skins-category-1)
            * [📄 ***AddSkins_Global.inc***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#addskins_globalinc--global-configuration-for-the-add-skins-page)
            * [📄 AddSkins_(Any index).inc](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#addskins_xyinc--configuration-on-page-y-of-add-skins-category-x)
         * 📁 [***PreviewIcon***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#previewicon--preview-icons)
            * 🖼️ Sample.CategoryA_AAA.png
            * 🖼️ Sample.CategoryA_BBB.png
            * 🖼️ Sample.CategoryB_CCC.png
            * 🖼️ Sample.CategoryB_DDD.png
         * [📄 ***Global.inc***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#globalinc--global-configuration-file)
         * [🖼️ ***PackIcon.png***](https://github.com/SteveHsuDrawing/quanto/wiki/Quanto-Add%E2%80%90ons-(Developer-Document)#packiconpng--pack-icon)
      * 📁 CategoryA
         * 📁 AAA
            * ⚙️ 1x1.ini
            * ⚙️ 2x2.ini
         * 📁 BBB
            * ⚙️ 4x2.ini
            * ⚙️ 4x4.ini
            * 📄 Settings.inc
            * 📄 SkinSettings0.inc
            * 📄 SkinSettings1.inc
      * 📁 CategoryB
         * 📁 CCC
            * ⚙️ 1x1.ini
            * ⚙️ 2x2.ini
         * 📁 DDD
            * ⚙️ 4x2.ini
            * ⚙️ 4x4.ini
            * 📄 Settings.inc
            * 📄 SkinSettings0.inc
            * 📄 SkinSettings1.inc

Among them, words with bold font represent required folder/file. These files are described in detail in the following entries.

# Folder/file description

## Add-on folder name

This name is **ONLY allowed to have English letters and numbers**, without any punctuation marks or special symbols, as it is also used in variables.

|Sample|Is it right?|
|-|-|
|Sample|✓|
|Samp10|✓|
|Sam#ple#|X|
|Sam(ple)|X|
|Sam[ple]|X|
|Ṡȧṁṗĺė|X|

## @ / Resources Folder

### Global.inc / Global configuration file

The document must have the following paragraphs:

```INI
[Variables]
AddonFolderName=(AddonFolderName)
@include=#@#Global.inc
@include2=#ROOTCONFIGPATH#Addons\#AddonFolderName#\@\Language\Global.inc
@include3=#ROOTCONFIGPATH#Addons\#AddonFolderName#\@\Language\en-us.inc
```

If you need multilingual support, add a line:

```INI
@include4=#ROOTCONFIGPATH#Addons\#AddonFolderName#\@\Language\#Language#.inc
```

> This needs to take into account the languages currently supported by Quanto. If you use a language that is not supported by the current version of Quanto, it will not take effect. If you are interested, welcome to [join the translation project](https://github.com/SteveHsuDrawing/quanto/blob/main/CONTRIBUTION.md#Translation).

### PackIcon.png / Pack Icon

Icons are preferably square. Here is the default icon:

<div align="center"><img src="https://github.com/SteveHsuDrawing/quanto/assets/122773837/8b48b9d8-ed97-49dd-a7a4-3b133a771840" width=64></div>

### Language / Language folder

#### Global.inc / Global language file

The document must have the following paragraphs:

```INI
[Variables]
AO_Inf.(AddonFolderName).Name=(Name on display. Half-width special symbols are not allowed)
AO_Inf.(AddonFolderName).Description=(A short description)
AO_Inf.(AddonFolderName).Version=(Version. e.g. 1.0.0)
AO_Inf.(AddonFolderName).Author=(Author's name)
AO_Inf.(AddonFolderName).License=(License. Optional)
AO_Inf.(AddonFolderName).ApplyTo=(Applicable version. You can fill in the current version. e.g. 1.31 Release)
AO_Inf.(AddonFolderName).Website=(Website. Optional)

(AddonFolderName).(CategoryName)_(SkinName).Styles=...
; ...
```

In "styles" lines, you can enter skin's styles or sizes (e.g. 1x1; 2x2...) and these variables:

|Variables name|Display in English|Usage|
|-|-|-|
|T.sizes_or_styles|size(s) or style(s)|It can be used when it is difficult to describe its various styles or sizes.|
|T.Special_Settings|Special settings|It has its own settings.|
|T.Customizable_size|Customizable size|It can be resized by the user.|
|T.Adaptive|Adaptive|Its size is adaptive and usually does not require the user to set it himself.|
|T.Windows_10_or_Newer_Required|Windows 10 or newer required|It requires Windows 10 or newer system to function properly.|
|T.Internet_Connection_Required|Internet connection required|It requires Internet connection to function properly.|
|T.High-occupancy_Attention|High-occupancy attention|It consumes a lot of system resources.|

When using variables, add # on either side of them. e.g. `4 #T.sizes_or_styles#` -> 4 size(s) or style(s)

#### en-us.inc / English language file

Please write the pronoun of the term or sentence under the section `[Variables]`, and then write its display. e.g.

```INI
[Variables]
(AddonFolderName).(CategoryName)_(SkinName).Name=...
; ...

T.Sample=Sample
OT.Try_it=&Try it
S.Widget_Sample.1=The quick brown fox jumped over the lazy dog.
```

Above, "T" is the term prefix, "OT" is the context menu option prefix, and "S" is the sentence prefix.

> It should be noted that:
>
> * In the context menu, the "T" in "**&T**ry it" is underlined. Pressing the "T" key at this point will also perform the operation, just like clicking the item with the mouse.
>
> * When you need to wrap lines in a paragraph, insert `#CRLF#` in the line breaks instead of just wrapping.

When you need to use the word "Sample" in the String Meter in the panel, enter the variable `#T.Sample#`.

> Of course, you can also write directly, but this may not be conducive to possible subsequent multilingual adaptation.

> Eventually, this document can be in non-English - whatever you want.

#### Other language files

For other language files, name the file in ISO 639-1 and ISO 3166-2 formats. Such as: `en-us`, `zh-cn`, etc.

It is best to have the same number of lines as the English language file above.

### Pages / Pages folder

#### AddSkins_Global.inc / Global configuration for the Add Skins page

It is divided into two parts.

> Unless otherwise specified, the following serial numbers are arranged from left to right.

##### Large category

The document must have the following paragraphs:

```INI
[Variables]
P1X.Hidden=(0/1)
; ... (1-5)
P5X.Hidden=(0/1)

P1X.Name=(Display name)
; ... (1-5)
P5X.Name=(Display name)

P1X.Folder=(Folder name)
; ... (1-5)
P5X.Folder=(Folder name)
```

`P(Large Category Index)X.Hidden` determines whether the large category is displayed or not. 0 means show and 1 means hide.

`P(Large Category Index)X.Name` represents what name the category will display in Quanto Settings.

`P(Large Category Index)X.Folder` represents which folder the large category will call. This refers to the folder in the root directory of Add-ons. If you follow the above example, you need to fill in `CategoryA` and `CategoryB` here.

##### Small category

> Unless otherwise specified, the following serial numbers are arranged from left to right.

The document must have the following paragraphs:

```INI
P11.Hidden=0
; ... (11-15)
P15.Hidden=0

P11.Name=(Display name)
; ... (11-15)
P15.Name=(Display name)

P21.Hidden=0
; ... (21-25)
P25.Hidden=0

P21.Name=(Display name)
; ... (21-25)
P25.Name=(Display name)

; ...... (1X-5X)

P51.Hidden=0
; ... (51-55)
P55.Hidden=0

P51.Name=(Display name)
; ... (51-55)
P55.Name=(Display name)
```

#### AddSkins_11.inc / Configuration on page 1 of "Add Skins" category 1

#### AddSkins_XY.inc / Configuration on page Y of "Add Skins" category X

### PreviewIcon / Preview icons

# How to write a skin