## Kaptain Context-Free Grammar  

<b>Kaptain</b> is a <i>context-free grammar</i> (<b>CFG</b>) developed by Zsolt Terék.  

According to the <a href="https://en.wikipedia.org/wiki/Context-free_grammar">Context-free Grammar Wiki</a>,  
<ul>A <i>context-free grammar</i> "... is a certain type of formal grammar: a set of production rules that describe all possible <i>strings</i> in a given formal language. Production rules are simple replacements."  
<br>
It "provides a simple and mathematically precise mechanism for describing the methods by which phrases ... are built from smaller blocks, capturing the <i>block structure</i> of sentences in a natural way."  
</ul>
Nice definition, but what does it mean?  This document will explore the <b>Kaptain</b> language and it's relationship to <b>CFG</b>.  Let's start with some terminology to help in understanding the <b>Kaptain</b> manual.  
<br>
<b><u>Terminal, Nonterminal, and Start symbols.</u></b>  

<ul>  
  <dl>  
    <dt>Non-terminal Symbols</dt>  
      <dd>  
        <li>  
          variables - nonterminal symbols comprise a finite set of other 
          symbols, each of which represents a language;  
        </li>  
        <li>  
          are always the left-hand side of the production rule 
          (more on that below);  
        </li>  
        <li>  
          production rules are simple replacements or concatenations - the
          nonterminal symbol will not appear in the resulting formal language;  
        </li>  
      </dd>  
    <br>  
    <dt>Terminal Symbols</dt>  
      <dd>  
        <li>  
          symbols of the alphabet of the language being defined.  
        </li>  
      </dd>  
    <br>  
    <dt>Start Symbol</dt>  
      <dd>  
        <li>
          contains the constructed language.  
        </li>  
      </dd>  
  </dl>  

  There is no distinction between a <i>nonterminal</i> and a <i>terminal</i>. 
  Everything is just a <i>string</i>.  
  If there is a rule associated with that <i>string</i> then it is a <i>nonterminal</i>,
  otherwise it’s a <i>terminal</i>.  
</ul>

<b><u>Writing <i>production rule</i>s.</u></b>

All <i>production rules</i> have the following format:  

<ul>  

    V -> w  

</ul>  

Where <b>V</b> is a single nonterminal, and <b>w</b> is a sequence 
of <i>terminals</i> and <i>nonterminals</i>.  
