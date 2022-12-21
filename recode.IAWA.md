## Description
Recode a string of IAWA wood anatomical character states to a table amenable for multivariate analyses.

## Usage
```
reacode.IAWA(strings, names, split = "-", code_variable = "v$", 
            code_unsure = "\\?$", lookup, lookup.idx = NULL, value = 1, 
            value_variable = 0.5, value_unsure = NA, var.qual = NULL, 
            var.quant = NULL) 
```

## Arguments
```
# Required
strings        CHR  vector of IAWA strings
names          CHR  vector of names (same length as <strings>) corresponding to strings
lookup         DF   lookup data.frame used to convert IAWA strings to recoded characters

# Optional
split          CHR  character used to split <strings> [default: "-"]
code_variable  CHR  character or regular expression representing string subset coding for variable character states [default: "v$"]
code_unsure    CHR  character or regular expression representing string subset coding for unsure character states [default: "\\?$"]
lookup.idx     NUM  vector of 3 numbers, indicating column number in <lookup> matching IAWA, RECODED, and QUANTITATIVE_VALUE_ASSIGNED. If set to default (NULL), then the numbers will be guessed automatically based on <lookup>.
value          NUM  value assigned if character state is present and not variable [default: 1]
value_variable NUM  value assigned if character state is present and variable [default: 0.5]
var.qual       CHR  character vector denoting qualitative characters (must be in lookup[,lookup.idx[2]]). If set to default (NULL), then the variable(s) will be guessed automatically.
var.quant      CHR  character vector denoting quantitative characters (must be in lookup[,lookup.idx[2]]). If set to default (NULL), then the variable(s) will be guessed automatically.
``` 

## Value
a `list` with the following components:

```
list       list with character table for each string
df         same as <list> but converted to data.frame
args       list of arguments passed.
```
