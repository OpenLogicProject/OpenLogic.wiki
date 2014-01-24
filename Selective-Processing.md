Text can be marked up for selective processing.  OLP uses a list of [[toggles]] for this.  They can be set to on or off using \toggletrue{_taglist_} and \togglefalse{_taglist_}. 

To include a (long) piece of text only if at least one tag in a tag list is active, surround it by
> \begin{blocktag}{_taglist_}
> ...
> \end{blocktag}

To include a (short) piece of text depending on whether a tag is active or not, use
> \printtag{_taglist_}{_text to print_}{_alternative text_}

The blockif environment and \printif command work as above, but instead of a simple tag list the argument may be a boolean expression in etoolbox's format. Since tags are toggles, they can be accessed using the "togl {_toggle_}"

> \printif{not togl {math} and not togl {phil}}{some text}{}