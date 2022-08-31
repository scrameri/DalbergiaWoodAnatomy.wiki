'''
## Usage
  # strings   CHR  vector of IAWA strings
  # names     CHR  vector of names (same length as <strings>)
  # split     CHR  character used to split <strings>
  # code_variable CHR regex used to find variable character states
  # code_unsure   CHR regex used to find unsure character states
  # lookup    DF   lookup data.frame used to convert IAWA strings to recoded characters
  # lookup.idx NUM vector of 3 numbers, indicating column number in <lookup> matching IAWA, RECODED, and QUANTITATIVE_VALUE_ASSIGNED
  # value     NUM  value assigned if character state is present and not variable
  # value_variable NUM value assigned if character state is present and variable
  # var.qual  CHR  character vector denoting characters (must be in lookup[,lookup.idx[2]])
  # var.quant CHR  character vector denoting quantitative characters (must be in lookup[,lookup.idx[2]])
'''