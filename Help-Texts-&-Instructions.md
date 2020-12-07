# Homepage
Selecting a widget to be shown on the homepage (www.policat.org) / Featured action
To show widgets on the homepage as "Featured action", do this: 
Go into the desired action, select "edit" and switch "Promote on homepage" to "yes". Thats the general setting for the whole action. If it is set to "no", no widget will be displayed on the homepage, whether one is selected in step 2 or not. 
Go into the english translation and select a "Widget for Homepage". Save and thats it. 
Notes:
only english widgets are shown on the homepage because other languages are not supported there.
If several widgets are chosen to be shown as "Featured action", the homepage will display the one widget with the most signings during the last 24 hours. 

# Keywords
Keywords are used to insert special content into E-mails or default texts of the system. The placeholde for a keyword is always #KEYWORD# and is replaced with this special content. 

Keywords are e.g. used in validation-E-mails during the signing of an action, the privacy policy, tell-your-friend-mails, target lists, privacy agreements or else. 

#USER-NAME# inserts the user name
#VALIDATION-URL# inserts the URL to validate an E-mail-adress, e.g. for signing an action or for registration of an user to PoliCAT
#EDIT-URL# inserts the URL to edit a widget, which you created via "embed this"

#TITLE# inserts the text from the field "title" of the action, which can be defined in the translations of an action
#TARGET# inserts the text from the field "target" of the action, which can be defined in the translations of an action
#BACKGROUND# inserts the text from the field "background" of the action, which can be defined in the translations of an action
#INTRO# inserts the text from the field "intro" of the action, which can be defined in the translations of an action
#BODY# inserts the text from the field "body" of the action, which can be defined in the translations of an action
#FOOTER# inserts the text from the field "footer" of the action, which can be defined in the translations of an action
#EMAIL-SUBJECT# inserts the text from the field "email subject" of an e-mail-action, which can be defined in the translations of an action
#EMAIL-BODY# inserts the text from the field "email body" of an e-mail-action, which can be defined in the translations of an action
#REFERER-URL# inserts the URL from the website, where a widget has been embedded
#READMORE-URL# inserts the "read more" URL of the action

#DATA-OFFICER-NAME# inserts the name of the Data Officer of the campaign
#DATA-OFFICER-ORGA# inserts the organization of the Data Officer from its user settings

# Languages and language files
How to handle languages and language files:
https://www.policat.org/admin/language
As an admin, you can administer the languages of the system and the necessary language files. You cannot delete any language. 
Create a language: 
Click on "Create Language"
Fill out the ISO-Code of the new language, her name and a order number. The order number is only for sorting.
Administer language files & language content
Select the desired language with a click on "Edit" 
Download the language file. Its held in .xml code, which can be shown with text editors or similar tools. We recommend the editor "Notepad++" for editing the .xml-file. 
Make a copy of the current/old language file. 
Be sure you made a copy of the current/old language file. 
Open the language file with the editor. The interessting lines look like that: 
<trans-unit id="1">
    <source>Privacy policy</source>
    <target>Bizalmas adatkezelés</target>
   </trans-unit>
For your translation, you are only interested in changing the content between <target>  </target> and nothing else!
Change your text between the <target>-tags
Save the language file with the same filename
Upload it into PoliCAT on the same page where you downloaded it. Ready. 
If you experience errors or problems after you uploaded your new language file, you made a mistake. Then upload your original language file which you had backuped in step 4 and try again. 