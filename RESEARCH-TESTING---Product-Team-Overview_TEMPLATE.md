@Dsgjcat
@dsgjcat

## Objective: attempting to create a form/table - with embedded input elements - in Markdown 

## GitHub Support
submitted a question via Help/Contact Us on 3/7/18
  > A: Hi Scott! Thanks for writing in! I am not aware of such functionality. If I am understanding what you would like to do, it sounds wikis are not the best medium. Would Google Forms or Sheets be better for what you are looking to do? Cheers, Petros

## GitHub Help Pages
https://guides.github.com/features/mastering-markdown/

https://help.github.com/articles/organizing-information-with-tables/
  > You can build tables to organize information in comments, issues, pull requests, and wikis

## Internet Search Results
https://talk.commonmark.org/t/introducing-markdown-extensions-for-form-input/432
  > "A few years ago, i created some extensions for markdown - specifically for collecting user input. Scroll to the bottom for an example of creating a form"

https://stackoverflow.com/questions/24051693/input-form-in-markdown
  > "this is a fork of ChiperSoft's fork of the WMD Editor. WMD is a javascript code editor and parser for the Markdown formatting language. The goal of this fork is to add support for simple input elements and forms to Markdown."


## Test Syntax

| First Header  | Second Header |
| ------------- | ------------- |
| Content Cell  | Content Cell  |
| Content Cell  | Content Cell  |

- [x] Finish my changes
- [ ] Push my commits to GitHub
- [ ] Open a pull request

:+1: 

<input type="text" id="name" name="name"/>

<input type="text" name="Choose an Email ?"/>
<BR>
Choose a password
<input type="password" name="Choose a password"/>
<BR>
Describe why you want to register
<textarea name="Describe why you want to register"><textarea>   
<BR>
<input type="button" value="ok" />

Drop-down list
Choose a *car*:
*  [  Volvo  ]
*  [  Saab   ]
*  [- Fiat  -]
*  [  Audi   ]

Buttons
submit button: [>> TEXT HERE <<]
reset button: [!! TEXT HERE !!]

!form: Form Header Name
!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!!

Choose an *email*?:  ______________
Choose a *password*: ***___________

Describe why you want to register:
[________________________________]
[________________________________]{description}

*Gender*: [ "male" / "female" ]
