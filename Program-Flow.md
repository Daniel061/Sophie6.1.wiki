## This is a brief description of Baby6.1 program flow.

1. * **[main()]**
   
         The entry point with a while()loop that watches for an end command that terminates the program.
1. * [c_Brain.h::ProcessUserInput()]
1. *     Receives user input from main()
1. *     Runs a sub-process CheckForGreetings() to perform salutations if necessary
1. *     Runs a copy of that data through c_Sentence.h::CommandCheckSentence.Parse() to execute possible commands at CommandTrap()
1. *     Returns to main() if a command was found
1. *     If no command, the data is parsed in the normal c_Sentence.parse() class.
1. *     The process c_Brain.h::SetWordTypes() is called.
1. *        This routines checks memory and tries to set the word types in c_Sentence.h::SetWordTypes()
1. *        It also uses the c_Language.h class to get assistance with these words.
1. * [c_Brain.h::FindSubject()]
1. *     This process looks at patterns and structures of the sentence to try and determine the subject matter.
1. * [c_Language.h::PatternReview]
1. *     Patter review looks at the above created pattern and makes assumptions based on grammar rules and flow.
1. *     The suggested new pattern is returned along with a confidence level.
1. * [c_Brain.h::FindSubject()]
1. *     This process is called again to see if after pattern review, a better subject location has been found.
1. * [c_Cortex.h::DecipherCurrentSentence()]
1. *     This class now takes over the sentence interpretation.
1. *     An Understanding Level is calculated based on the quantity of words vs the quantity of known word types.
1. *     Multiple sub-processes are tasked with working on the sentence based on the understanding level.
1. * [c_Brain.h::StoreNewWords]
1. *     Memory is updated about the new words just learned.
1. *     Subjected data has been updated along the way.
1. *     User and/or program information has also been updated.
1. * [main()]
1. *     Control is returned here awaiting more user input.



