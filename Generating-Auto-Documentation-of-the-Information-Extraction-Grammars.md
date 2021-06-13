# Generating Auto-Documentation of the Information Extraction Grammars

The underlying library used for information extraction (IE) now supports [auto-documentation of an IE grammar](https://github.com/clulab/processors/pull/502).  As a happy consequence, now users of `tomcat-text` can use this functionality to generate markdown files to understand the IE out better.

## How to generate the documentation

There is an app that can be run [org.clulab.asist.RunGrammarDemo](https://github.com/clulab/tomcat-text/blob/master/src/main/scala/org/clulab/asist/RunGrammarDemo.scala) that will generate these files.

To run this, from the command line:

  > sbt "runMain org.clulab.asist.RunGrammarDemo [outputdir] [masterfile]"

where ```[outputdir]``` is the location where you want the two files written and ```[masterfile]``` is the path to the master file _inside the jar_ (i.e., relative to `src/main/resources`, and with a leading `/`).
As an example, the primary master file for the ASIST tomcat-text program is [here](https://github.com/clulab/tomcat-text/blob/master/src/main/resources/org/clulab/asist/grammars/master.yml), so you would use this invocation:

  > sbt "runMain org.clulab.asist.RunGrammarDemo [outputdir] /org/clulab/asist/grammars/master.yml"


## What is produced

There are two files produced with the above app: `outputdir/extraction_schemas.md` and `outputdir/rule_schemas.md`
The first is likely what external users would be most interested in, as the schemas are aggregated by _type_, regardless of how many rules are used internally to extract Mentions of that type.  

### Extraction View (extraction_schemas.md)

This view is organized by Extraction type (i.e., the Mention _label_), with some limited insight as to how they are produced.  

#### The information given for each Extraction type is:

- **rules**: a list of the internal rules that are used to extract these Mentions.
- **label hierarchy**: the ordered list of labels for the Mention based on the internal Mention taxonomy.  The first label is the most specific and the last is the most general.
- **priorities**: the epochs in which the rules to extract these mentions are applied.  Lower priorities are extracted _first_, and so higher priority rules can find Mentions composed of earlier found Mentions.
- **keep**: whether or not Mentions of this type are kept in an of themselves, note that if a `keep=false` Mention becomes an argument of a `keep=true` Mention, then it _will_ be kept, but _as the argument only_.
- **arguments**: If there are no arguments for Mentions of this type, that will be displayed.  Else, the argument info will be given in a second table.

#### Argument information:
- **name**: the name (i.e., role) of the argument.
- **labels**: the one or more possible Mention labels this argument may occur as.  **NOTE**: this list is NOT the same ordered list / full taxonomy path as above, rather is is a list of the most specific labels only.
- **quantifier(s)**: List of quantifications possible, given the rules for Mentions of this type.  Odin arguments can be quantified in several ways.  First, they may be optional (`?`), meaning that if they can be added, given a particular sentence, they will be, but if not the Mention can still be found.  Further, they can be allowed to match multiple arguments.  For example, in the sentence _Ferdinand ate ice cream and pop tarts._, if you made a rule to extract eating events and used a `+` quantifier with the food argument (`food: Food+ = ...`), then the Mention would have two separate arguments (_ice cream_ and _pop tarts_).  The quantifiers you may see are: `?` (arg is optional), `+` (you need at least one, can have as many as are there), `(_min_, _max_)` (you need at least `min` and can have up to `max`, where `min` can be 0).
- **required**: List of whether this argument is optional or required for each rule that extracts Mentions of this type.  So, for external use, if you see a `false` anywhere in this list, you will _sometimes_ see this argument with Mentions of this type, and sometimes not (because it is not always required).  While this information can be inferred from the quantifiers, to make it easier it is stated separately. 


### Sample Output:

###  You

|Attribute        |  Value | 
| :--------       | :---- |
|rules            | _you_token_capture_ 
|label hierarchy  | [`You`, `Entity`, `Concept`] 
|priorities       | `1`
|keep             | `true` 

_No arguments_

----------------------------------

###  ChangePriority

|Attribute        |  Value | 
| :--------       | :---- |
|rules            | [_change_priority2_, _change_priority_] 
|label hierarchy  | [`ChangePriority`, `ComplexActions`, `Action`, `EventLike`, `Concept`] 
|priorities       | `3+`
|keep             | `true` 
|actions | `removeResearcher`

_Arguments_
|name        | **label(s)**  | **quantifier(s)** | **required?**|
| :--------  | :----         | :----             | :---- 
| _target_ | [`Victim`, `Person`] | _none_ | `true`
| _person_ | [`Entity`, `Entity`] | `?` | `false`

----------------------------------

###  MakeCommitment

|Attribute        |  Value | 
| :--------       | :---- |
|rules            | _commit_to_something_ 
|label hierarchy  | [`MakeCommitment`, `Commitment`, `ComplexActions`, `Action`, `EventLike`, `Concept`] 
|priorities       | `7+`
|keep             | `true` 
|actions | `removeResearcher`

_Arguments_
|name        | **label(s)**  | **quantifier(s)** | **required?**|
| :--------  | :----         | :----             | :---- 
| _target_ | [`Action`] | _none_ | `true`
| _person_ | [`Self`] | `?` | `false`

----------------------------------

### Rule View (rule_schemas.md)

This view centers on the internal rules that produce the mentions.

#### The information given for each rule is:
- **type**: the rule type used (token, dependency graph, or cross-sentence).
- **labels**: the ordered list of labels for the extracted Mention based on the internal Mention taxonomy.  The first label is the most specific and the last is the most general.
- **priority**: the epoch the rule is applied in, can be a single epoch (e.g., `2`), a range(e.g., `2-3` or `2+`), or a set (e.g., `{2,4,6}`).
- **keep**: whether Mentions produced by this rule should be output by the ExtractorEngine if they are not incorporated into another Mention.

Additionally, if the rule has arguments, for each argument we produce the information described above (see `Extraction View` section), but here not aggregated across several rule, only for this particular rule.


### Sample Output:

#### rule: _agree_token_match_

attribute | value
-----  |   ---- 
type | `TokenExtractor`
labels    | [`Agreement`, `Communicate`, `SimpleActions`, `Action`, `EventLike`, `Concept`]
priority  | `2`
keep      | `true`


&nbsp;

--------

#### rule: _agreement2_

attribute | value
-----  |   ---- 
type | `TokenExtractor`
labels    | [`Agreement`, `Communicate`, `SimpleActions`, `Action`, `EventLike`, `Concept`]
priority  | `2`
keep      | `true`


&nbsp;

--------

**argument name** | **label(s)** | **quantifier** | **required?**
:---- | :---- | :---- | :----
 source | `Concept` | `?` | `false` 
 target | `Concept` | `?` | `false` 

&nbsp;

--------
