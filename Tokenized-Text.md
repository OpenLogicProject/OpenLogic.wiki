Some terms are _tokenized_, i.e., they aren't printed as typed but are used to look up what should be printed at the corresponding location. This isintended to enable users to alter terminology to their liking without having to search-and-replace text across dozens of files.  For instances, a user may have a preference of "interpretation" over "structure," of "wff" over "formula," or simply prefers "formulas" to "formulae".  

Tokens are defined in [open-logic-tokens.sty](https://github.com/OpenLogicProject/OpenLogic/blob/master/open-logic-tokens.sty) using the command \settexttoken{_token_}{_printed text (singular)_}{_printed text (plural)_}.

Tokens are used in text as !!{_token_} (to produce a singluar replacement text) or !p{_token_} to produce a plural version.

Here is a list of all tokenized text. Please add any new tokens you'd like to see used (especially if you are using them), with the default replacement text

Existing tokens

* formula: formula/formul{\ae}
* variable: variable
* constant: constant symbol
* predicate: predicate symbol
* function: function symbol
* identity: identity predicate
* conditional: conditional
* biconditional: biconditional
* falsity: falsity

Requested tokens