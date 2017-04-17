Welcome to the LinksToPDFs wiki!

# Program:   
linksToPDFs

# Pieced together by:    
Mike Tjoelker (with help from StackOverflow!)

# Last updated:
16 April 2017

# Purpose: 
This python program is being designed based on the desires of a client running the website www.agentorangegmo.com.
Client wants all linked sources on her webpage to be saved as PDFs, in case any linked articles are taken offline.
Client has ~180 linked sourced, and I am too lazy to save them all one by one, so decided to try writing my first Python program instead, so it could do it for me.
         
This program will take sites given to it, find all links referenced on those sites, and convert each link to a PDF 
to be stored locally. Some pages return errors (are either offline or are not URI friendly for the PDF converter). 
These pages will be printed to the screen and will include the error number.         

Upon running this from Windows cmd, I suggest: python ./linksToPDFs > messages.txt
(so that printed errors and other information will be put in a text file)

# Current version:
16 April 2017  - As of now, code is very sloppy and not general enough (bad reusability for anyone other than me)

# Desired changes:
1. Program should take a text file with a list of web pages on it, that it will gather links from 
   (as of now this is hardcoded in, one link at a time)
2. Don't need two lists - everything could be filtered properly in one
3. Would be nice to output a list of all sites that could not be reached 
   (so that client knows which sources no longer work)
4. Name PDFs descriptively (ex: 1_ArticleTitle.pdf or 2_HomePageName.pdf) - how do I gather this info?