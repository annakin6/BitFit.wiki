Here I will go through the changes I made to take BitFit from a Java instructional tool, to one for learning C.

## Commits
These are the commits involved in making this change
* [Change instructional language from Java to C](../../commit/89d7fe2d0ad9fe467e2467d5eb2e65108d67b568)
* [Require file name](../../commit/dc7f0bf23302ee26ed6ae8f688581f14fd08bb1e)
* [Change starter code to C](../../commit/f7a997c2604586bf8ec9a125e124b70093781ad3)
* [Fix fontawesome](../../commit/df9f640aef301550bbe7234fdee8658836156cba)
* [Make changes to Manage all Questions](../../commit/2d7fdc5aabbe993b7ad55688f561f1fab222ec5b)
* [Fix running problem in edit/add question](../../commit/b56d07540934076d90e847624f80ea1836fce81d)

## Files modified
These are all the files that were modified in order to switch from Java to C, with a little summary of the changes that were made to each one
* [server/api/cli/cli.controller.js](../../blob/master/server/api/cli/cli.controller.js) 
 * This is where the REAL difference is. Here we control how the code is compiled and run
* [client/app/admin/editContent/editContent.controller.js](../../blob/master/client/app/admin/editContent/editContent.controller.js)
 * Changed to user `fileName` instead of `className`
 * Changed syntax highlighting on line 241
* [client/app/lessons/lessons.controller.js](../../blob/master/client/app/lessons/lessons.controller.js)
 * Changed editor syntax highlighting to C on line 29
* [client/app/lessons/topics/topics.controller.js](../../blob/master/client/app/lessons/topics/topics.controller.js)
 * Changed every `.java` to `.c`
 * Changed syntax highlighting on line 284

The changes to html files mainly involved changing the wording of instructions to describe C instead of Java
* [client/app/admin/editContent/editContent.html](../../blob/master/client/app/admin/editContent/editContent.html)
* [client/app/admin/allQuestions/allQuestions.html](../../blob/master/client/app/admin/allQuestions/allQuestions.html)
* [client/app/lessons/questionInstructions/question-instructions.html](../../blob/master/client/app/lessons/questionInstructions/question-instructions.html)