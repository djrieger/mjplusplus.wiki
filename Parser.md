Grammar engineering
* SLL(k): what value for k?
* (probably) adapt grammar definition
* determine operator precedences for precedence climbing
* determine first and follow sets for each nonterminal (grammophone and other tools didn't work; do it by hand or code a fix point iteration (c.f. earley-parser implementation from the lecture (übung 5))
* excel sheet with a first try for the first sets: https://docs.google.com/spreadsheets/d/1ullAcAuh3I0_G25Ux7Z_MqehKiK58LLcEZ4j3jNnfGs/edit?usp=sharing

Parser implementation
* if the `parseNonterminal()`-functions remain private, they could also be declarated as lambda functions in `Parser::start()`
* determine the functions that benefit from precedence climbing.
* panic mode?