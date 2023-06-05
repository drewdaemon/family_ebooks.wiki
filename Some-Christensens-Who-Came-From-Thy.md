_Some Christensens Who Came From Thy_ is available as a PDF scan. We are currently in the process of converting this PDF to an EPUB.

## Project plan
- [x] Run OCR on the PDF
- [ ] Prepare raw result for EPUB conversion
  - [x] Annotate headings
  - [x] Build dynamic ToC
  - [ ] Correct OCR mistakes in the text
  - [ ] Annotate page numbers
- [ ] Post-conversion tasks
  - [ ] Add images
  - [ ] Correct non-textual mistakes (translations, genealogy, etc)

## Manual editing process
We perform this process on computer-generated output of the OCR to
- annotate headings, quotes, and other features according to [markdown syntax](https://daringfireball.net/projects/markdown/syntax)
- correct mistakes introduced during OCR

### Getting started
- Download [the PDF of the book](https://github.com/drewdaemon/family_ebooks/blob/main/some_christensens_who_came_from_thy/book.pdf) for reference.
- If you haven't already gotten an assignment, email Andrew.
- You will receive your assignment by email in a plain text file `.txt`. You can open this file with your editor of choice.
- Open the file and make the required corrections (see below), referencing the PDF. 
  - **Note:** If this is your first time, consider sending Andrew the first few pages you do for feedback so that we can address any misunderstandings or technical issues early.
- Copy the finished text into an email back to Andrew.

### General guidelines
- One space after periods (not two)
- Correct obvious punctuation, capitalization, and spelling errors (except in quotations from other sources)
- For photo pages, don't worry about doing any editing except optionally correcting OCR mistakes in the captions and adding the correct page numbers to the `<span>`. Usually these page numbers have a letter at the end. For example `<span id="page-14a"></span>`.

### Required corrections

Make the following changes as you're reading through.

#### Remove newlines in paragraphs
The book was printed with a set number of characters per line which created lots of newlines and many hyphenations. Remove these newlines and hyphens so that each paragraph is a single line of text (its fine if it wraps in your editor).

**Example**
> to consign it to the flames of a bonfire already con-  
suming other discarded rubbish. But something

**Correction**
> to consign it to the flames of a bonfire already consuming other discarded rubbish. But something

In other cases, there is a hyphen that should exist but happens to land at the end of the line.

**Example with an M-dash**
> fields and peoples spread out before his very eyes--  
> in ramparts of long-idle fortresses; settlements of

**Correction**
> fields and peoples spread out before his very eyes--in ramparts of long-idle fortresses; settlements of

#### Add missing dividers

In some places, the book includes a divider that looks like this.

`* * * * *`

Often the OCR has messed this up. Add it back in (5 asterisks).

#### Page number markers

HTML `span` tags have been inserted between each page. Add in the correct page number in place of the `??`. Also remove the page number header from the text.

**Example**
> \<span id="page-??"\>\</span\>  
> Emigration 56

**Correction**
> \<span id="page-56"\>\</span\>

Also, if `span` the span tag is surrounded by blank lines, remove them.

**Example**
```
some line

<span id="page-??"></span>

some line
```

**Correction** (notice the space)
```
some line<span id="page-??"></span> some line
```

Or if it is above a title, move it directly below

**Example**
```
<span id="page-??"></span>

## SOME TITLE
```

**Correction**
```
## SOME TITLE
<span id="page-??"></span>
```

#### Handle block quotations
Once in awhile an indented (block) quote is included (for example at the first of a chapter).

Annotate the quote according to markdown syntax (start with `>` to begin a quote and denote line breaks with a `<br>`). Also, remove the quotation marks since the quote is implied by the indentation.

```
> The ladies stood in Highloft <br>
their lord's return to see <br>
But every steed with blood was red, <br>
and empty each saddle-tree. <br>
The Knights bore out their shields <br>
and then must many weep!
```
### Remove extra spaces in large numbers
**Example**
> 1, 000, 000

**Correction**
> 1,000,000

#### Use HTML entities for special characters
When we started using special characters directly in the text, they got garbled during EPUB conversion. HTML entities are codes that begin with `&` and end with `;` and represent special characters. These codes survive the conversion process and render correctly in the ebook reader.

Here are a few entities for common characters as a quick reference
- `&oslash;` for "&oslash;"
- `&Oslash;` for "&Oslash;" 
- `&auml;` for "&auml;"
- `&frac12;` for "&frac12;"
- `&cent;` for "&cent;"

A full reference can be found [here](https://www.toptal.com/designers/htmlarrows/letters/). 

**Example**
> hjemmendobt

**Correction**
> hjemmend\&oslash;bt

## Post-processing

### Notable corrections (could add footnotes)
- Page 67 - the date of Else’s home-christening, from Mar. to Feb.
- Page 311 - possible footnote: `Note: In the translation of the letter on p. 311, one son, Johannes, was accidentally omitted and his birth date assigned to the next oldest, Hans Tausen.  It should read, "Hans Tausen M. Skaarup, born 1 Feb 1877; Johannes M. Skaarup, born 28 July 1878."  This omission has been corrected here.  (The middle initial M. of the original has been expanded to Mikkelsen for each child.)`
- Page 140, p. 2 - possible footnote: `"Actually, Niels Christian's birth (23 Apr 1853) as well as his christening in church two days later do appear in the Gettrup parish register (1849-73, p. 8), as do his death (21 Sep) and burial (2 Oct, p. 102).  Karen did, however, deliver a stillborn male child the following Apr 5th (p. 8).  It may be that they had intended to name this child, if a boy, after the infant Niels Christian who had died a few months earlier and therefore thought of this stillborn child as a second Niels Christian. "`
- Page 145 - mention that Ole Lukøye is a H. C. Andersen tale


### Other ideas
- Use the Danish slash-o in Søren for Soren (Kierkegaard), Ovesø for Oveso (-lake), København for Koberhaven [extra e], Ørum for Orum
- Standardize LDS vs L. D. S.
- Standardize block vs inline quotes.
- Format poetry
- Add page number support
