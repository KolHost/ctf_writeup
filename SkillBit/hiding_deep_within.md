## <span style="color:#e64340"> TITLE: Hiding Deep Within</span>

<span style="color:#2ea121">Description:</span>

**PLEASE HELP ME!!!!**

**I stayed up super late last night working on an insanely cool presentation about some of my favorite meme templates to share with my friends. I was so tired last night that I forgot to lock my computer when I went to sleep, and one of my roommates decided to pull a prank.**

**Somehow, he hid an image inside my presentation without putting it on any slides. Can you find it?**

File: <u>HighestQualityMemeTemplates.pptx</u>

Category: Forensics

**Writeup:**

We are given presentation file that holds hidden image inside it. At first I was trying to change object in file so maybe behind them the flag was but there wasn't.

After reading description carefully i got that images is not on slide.

> hid an image inside my presentation without putting it on any slides

So i started extracting files from this file:

```
unzip -l HighestQualityMemeTemplates.pptx 
Archive:  HighestQualityMemeTemplates.pptx
  Length      Date    Time    Name
---------  ---------- -----   ----
      394  1980-01-01 00:00   customXml/item1.xml
      219  1980-01-01 00:00   customXml/item2.xml
    12041  1980-01-01 00:00   customXml/item3.xml
      486  1980-01-01 00:00   customXml/itemProps1.xml
      335  1980-01-01 00:00   customXml/itemProps2.xml
     1149  1980-01-01 00:00   customXml/itemProps3.xml
      296  1980-01-01 00:00   customXml/_rels/item1.xml.rels
      296  1980-01-01 00:00   customXml/_rels/item2.xml.rels
      296  1980-01-01 00:00   customXml/_rels/item3.xml.rels
     1611  1980-01-01 00:00   docProps/app.xml
      710  1980-01-01 00:00   docProps/core.xml
      402  1980-01-01 00:00   docProps/custom.xml
    28811  2021-02-23 22:02   ppt/flag.png
   558041  1980-01-01 00:00   ppt/media/image1.jpeg
   416479  1980-01-01 00:00   ppt/media/image10.jpeg
    57635  1980-01-01 00:00   ppt/media/image11.jpeg
    56393  1980-01-01 00:00   ppt/media/image2.png
    23177  1980-01-01 00:00   ppt/media/image3.png
    13711  1980-01-01 00:00   ppt/media/image4.png
```

This isn't the whole output of given command.

<span style="color:#7b61ff">unzip -l</span> lists us the contents of zip archive without extracting files

What can we see from this outpust that there is file called **flag.png**.

So I extracted this file with this command 

```
unzip -d ppt HighestQualityMemeTemplates.pptx
```

It wrotes all files do directory named ppt.

After opening flag.png the flag appered:

```
MetaCTF{0h_b01_y0uv3_f0und_m33333}
```
