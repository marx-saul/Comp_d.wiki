== About ==
Comp_d is an SLR/LALR/LR(1) parser generator that can be calculated at the compile time.

== Quick Start ==
To use comp_d in your project, copy the entire folder "source/comp_d" and just write <code>import comp_d;</code> This library is published under the [http://github.com/marx-saul/Comp_d/blob/master/LICENSE.txt Boost Software License version 1.0].

== Usage ==
=== Statically Generating LR parser ===
If you wish to generate the parser by CTFE, you can use template <code>comp_d.inject.injectParser</code>.

'''Code Example 1''':
<source lang="d">
import comp_d;
import std.stdio: writeln;
// Symbol type required. 
enum : Symbol {
    Start, A, B, a, b
}
// This grammar accepts sequences of a, sequences of b, and empty sequence.
// 'a' is left associative, 'b' is right associative.
static const grammar_info1 = new GrammarInfo(grammar(   // declare by static const
    rule(Start, A),
    rule(Start, B),
    rule(A, A, a),
    rule(A, empty_),
    rule(B, b, B),
    rule(B, b),
));
alias parser1 = injectParser!(grammar_info1, "SLR",
    {writeln("accept!");},
    (x) {writeln("reduce by rule No.", x);},
    (x) {writeln("error! state No.", x);},
    {writeln("shift");}
);

// Function 'parse' takes any InputRange of Symbol type.
assert (parser1.parse([a, b, a]) == 1);    // error
writeln();
assert (parser1.parse([b]) == 0);          // accept
writeln();
assert (parser1.parse!(Symbol[])([]) == 0);         // accept

// Regarding 'a' as '(' and 'b' as ')' makes sence of this grammar.
static const grammar_info2 = new GrammarInfo(grammar(
    rule(Start, a, Start, b, Start),
    rule(Start, empty_),
));
alias parser2 = injectParser!(grammar_info2, "SLR");

// You can also parse statically.
static assert (parser2.parse!(Symbol[])([]) == 0);  // accept
static assert (parser2.parse([a,a,a,b,b,a,b,b]) == 0);   // accpet
static assert (parser2.parse([a,a,a,b,b,a,b]) == 1);     // error
</source>

=== See LR Table ===
Sometimes <code>injectParser</code> template gives you a message: "Conflicting occurs."

Then you can use <code>showSLRtableInfo(GrammarInfo)</code> to see where the conflicting occurs.

'''Code Example 1''':
<source lang="d">
import comp_d;
import std.stdio: writeln;
enum : Symbol {
    S, L, R, eq, star, id
}
static const grammar_info = new GrammarInfo(grammar(
    rule(S, L, eq, R),
    rule(S, R),
    rule(L, star, R),
    rule(L, id),
    rule(R, L),
), ["S", "L", "R", "=", "*", "id"]);

void main() {
    showSLRtableInfo(grammar_info);
}
</source>
