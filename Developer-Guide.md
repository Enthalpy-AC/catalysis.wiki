# Catalysis Contributor Rules

The rules for contributing to Catalysis are as follows:

* Any pull request should update testAll.py, the collection of unit tests, with full tests for edited features unless it pertains to data uploading.
* Any pull request should pass all tests in testAll.py.
* testAll.py is exempt from all style requirements.
* All unit tests should use checkFile or checkError.


* All code contributed should be adequately commented.
* All code contributed must be run through Pylint, with warnings and errors minimized. Pylint warnings can be left alone if the warning is due to Pylint, or the error is a refactor warning where any solution would be even messier. If you're working on this code, you are smart enough to make these judgment calls.
* All code contributed should be Pythonic.
* All code contributed should be well-commented. Things to comment include the purposes of a function, any non-trivial assumptions a function or procedure makes, how it interacts with other functions, etc.
* All code should follow Python's 79 character/line rule. Continuation from brackets, curly braces, and parentheses is the preferred way to achieve this.


* The commit history should be kept clean.


Before you start contributing, you should be familiar with the program's basic objectives and architecture:


* The program converts .txt files into a single .txt file containing a line of metadata, and then a line of a stringified JSON dict. This is read by [Ace Attorney Online](https://bitbucket.org/AceAttorneyOnline/aao-game-creation-engine/overview) (AAO) to produce the case.
* If catalysis.py receives three argument variables, those are treated as the macro file, the object file, and the frame file. These should be used if and only if you are testing.
* selector.txt specifies the folder to read other files from and handles automatically uploading Catalysis data to the AAO server.
* macro_parser.txt allows configuration, which controls how aspects of the program run, and creation of macros, which run several commands simultaneously.
* object_parser.txt creates profiles, evidence, places, popups, sounds, and music objects in the JSON dict.
* frame_parser.txt creates frame objects in tn the JSON dict. Due to the fact that dialogue writing is required, this has vastly different syntax than the other parsers.
* All parser functions follow the same general pattern of processing the text, initializing the actual parser, and then running a for-loop over all processed lines, where the parser's .next_method method is run on the next line. After this, a cleanup method is run to handle any final data validation.

Do not hesitate to ask a question if necessary!