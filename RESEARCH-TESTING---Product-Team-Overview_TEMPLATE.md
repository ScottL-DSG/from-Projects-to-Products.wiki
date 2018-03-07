@johncatlos

attempting to create a form/table - with embedded input elements - in Markdown 

have submitted a question via Help/Contact Us

internet search results:
https://stackoverflow.com/questions/24051693/input-form-in-markdown
  > "this is a fork of ChiperSoft's fork of the WMD Editor. WMD is a javascript code editor and parser for the Markdown formatting language. The goal of this fork is to add support for simple input elements and forms to Markdown."

form(action='/save')
  input(name='name')
  input(name='email')
  input(type='submit', value='Save')