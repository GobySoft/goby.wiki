## Please edit system and help pages ONLY in the master wiki!
## For more information, please see MoinMoin:MoinDev/Translation.
##master-page:WikiSandBox
#format wiki
#language en
= Wiki Sand Box =
'''Feel free to experiment here, after the four dashes below. Please do not create new pages without any meaningful content just to try it out!'''

You may want to open HelpOnEditing in a new window or tab while you edit.

----

{{{#!GraphViz dot
digraph finite_state_machine {
splines=true;
sep="+25,25";
overlap=scalexy;
nodesep=0.6;
	good -> good [ label = "p" ];
	bad -> bad [ label = "p" ];
	good -> bad [ label = "1-p" ];
	good -> bad [ label = "1-p"];

}
}}}

{{{#!GraphViz neato
 graph MOOS6 {
    MOOSDB -- { pHelmIvp iBellhop pAcommsHandler pEnvtGrad iHuxley } [dir=both color=red]
    iBellhop -- { 1 2 3 } [dir=both color=blue]
graph [overlap=false]
  }
}}}

{{{#!GraphViz dot
 graph G11 {
    a -- b [dir=both color=red]
    a -- c [dir=both color=red]
  }
}}}

{{{#!GraphViz dot
digraph G
{
 a -> b -> c;
 b -> d;
 a [shape=polygon,sides=5,peripheries=3,color=purple,style=filled];
 c [shape=polygon,sides=4,skew=.4,label="hello world"]
 d [shape=invtriangle];
 e [shape=polygon,sides=4,distortion=.7];
 }
}}}
{{{#!GraphViz dot
 digraph E {
 main -> parse -> execute;
 main -> init;
 main -> cleanup;
 cleanup -> main;
 execute -> make_string;
 execute -> printf
 init -> make_string;
 main -> printf;
 execute -> compare;
 }
}}}
<<Anchor(formatting)>>
== Formatting ==
''italic'' '''bold''' {{{typewriter}}}

`backtick typewriter` (configurable)

~+bigger +~ ~-smaller this is how it works  -~

{{{
preformatted some more
and some more lines too
}}}
{{{
#!python
def syntax(highlight):
    print "on"
    return None
}}}
{{{
#!java
  public void main(String[] args]){
     System.out.println("Hello world!");
  }
}}}
== Linking ==
HelpOnEditing MoinMoin:InterWiki

http://moinmo.in/ [[http://www.python.org/|Python]]

someone@example.com

There are anchor links here:
 * [[#anchorname1]]
 * [[#formatting|Anchor with description(to Formatting block)]]

=== Image Link ===
{{http://c2.com/sig/wiki.gif}}

== Smileys ==
/!\ Alert

<<ShowSmileys>>

<<Anchor(anchorname1)>>
== Lists ==
=== Bullet ===
 * first
  1. nested and numbered
  1. numbered lists are renumbered
 * second
 * third blockquote
  . deeper
=== Glossary ===
 Term:: Definition
=== Drawing ===
{{drawing:mytest}}
{{drawing:anywikitest.adraw}}
= Heading 1 =
== Heading 2 ==
=== Heading 3 ===
==== Heading 4 ====
