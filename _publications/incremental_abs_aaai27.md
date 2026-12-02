---
layout: default
title: 'Incremental Generation of <span class="nobr">Action Theory Abstractions</span>'
authors: <span class="nobr">Bita Banihashemi</span>, <span class="nobr">Yves Lesp&eacute;rance</span>, <span class="nobr">Yongmei Liu</span>, <span class="nobr">Matteo Mancanelli</span>
publication: Proc. of the 41st Annual AAAI Conference on Artificial Intelligence (AAAI 2027), Montr&eacute;al, Canada. To appear.
month: February
month_num: 2
year: 2027
type: conference
paper: 
doi: 
preprint: 
poster: 
code: 
abstract: 'In reasoning about action, abstractions can be used to facilitate planning or to provide high-level explanations of agent behavior. Previous works have formalized the concept of abstraction over situation calculus basic action theories (BATs), but the problem of synthesizing such abstractions is still open. We propose an incremental method for synthesizing an abstract BAT based on specifications provided by a knowledge engineer. One can introduce abstract actions that are mapped into Golog programs over the low-level theory and drop some low-level actions from the abstract BAT. One can also introduce high-level fluents that are mapped to low-level state formulas and drop some low-level fluents from the abstract BAT. The method allows the engineer to synthesize the abstract BAT step-by-step, providing the mapping along the way. The abstraction steps are validated to ensure that the resulting high-level BAT is guaranteed to be a sound and/or complete abstraction of the original low-level BAT. Abstraction steps that would fail to yield a sound/complete abstraction are rejected with an explanation for the failure, which guides the engineer towards a solution. We show that regression and SMT reasoning can be used to automatically generate the axiomatization of the new abstract actions and fluents.'
bibtex: |-
  @inproceedings{banihashemi2027incremental,
    title = {Incremental Generation of Action Theory Abstractions},
    author = {Banihashemi, Bita and Lesp{\'e}rance, Yves and Liu, Yongmei and Mancanelli, Matteo},
    booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
    year = {2027}
  }
ack: 
---
