* **books** — contains generated FB2 books. The tool saves books into directories with names of task IDs. A book has a name of the following syntax: _username.fb2.zip_.
* **css** — directory with Cascading Style Sheets files (_main.css_).
* **engine** — files with the processing logic:
     + _addEmail.php_ — adds emails to the DB.
     + _addTask.php_ — adds infomation on tasks to the DB.
     + _checkTask.php_ — checks if there is a similar task in the DB.
     + _getTasks.php_ — requests the DB to get all informaion on currently active tasks.
     + _inputProcessing.php_ — processing of data a user provided.
     + _processBlog.php_ — task processing (successive launching of modules).
* **html** — HTML output.
* **img** — images for HTML output.
* **js** — JavaScipt for HTML output.
* **lib** — libraries with functions:
     + _core.php_ — general functions as well as functions providing basic security.
     + _db.php_ — functions for interaction with the DB.
     + _fb2_functions.php_ — functions for building and parsing FB2 files.
     + _gmj_functions.php_ — functions for parsing GMJ blogs.
     + _simple_html_dom.php_ — third-party [PHP Simple HTML DOM Parser](http://simplehtmldom.sourceforge.net/).
     + _zip_functions.php_ — functions for archiving FB2 books.
* **status** — live display of task processing.
* _config.php_ — contains configurable parameters of the tool, such as DB access configuration, thresholds, timeouts and lists of public blogs to be ignored.
* _gmj2book.sql_ — empty DB with all the structure required for functioning.
* _index.php_ — index page.