I have modified a tool to be able to mass export and import BRE rules. The tool is able to mass export and only import the exported rules when the target BizTalk Business Rule Engine is empty, If the Business Rules Engine already has the same rule set it will error, I have checked in my changes in GIT hub out of fairness to the author of the original tool. 
 
[https://github.com/kianting/biztalk-rules-export.git](https://github.com/kianting/biztalk-rules-export.git)
 
# The problem
To Export a Business Rule Set in BizTalk out of the box tool is cumber some, manual and repetitive. The problem: you can only do export and import of rules one by one, you can’t do a mass export and mass import
 
 
When you export a rule or import one you need to use the Business Rules Engine Deployment Wizard.
  
The wizard will prompt you to choose an option to import or export.
 
The wizard do not have an option to export all, you must choose only 1 from the drop down.
 
The problem: you can only do export and import of rules one by one, you can’t do a mass export and mass import
 
 
# The Solution
Instructions on using the tool
1)      You can go to the link above to download the tool, run the tool in windows command prompt, you must run the command prompt using admin rights.

2)      Extract the files of the build folder into temp directory, and execute the BizTalkRulesUtility.exe with no option, upon a successful execution you will see two files being created.
- policy.export.xml
- vocab.export.xml
 
3)      Copy whole folder into the same location of the target server where you want the vocabulary and the rules to be imported.

4)      Import Vocabulary first, with the BizTalkRulesUtility.exe -iv option, once it is done move to step 5
 
5)      Now import the policies (rules) with BizTalkRulesUtility.exe -ip.
 
6)      Wait for the program to finish running, once it has finish running you have now successfully moved all your vocabularies and rules from one server to another.
 
