# The Remit of Dialogue

We had a very interesting discussion on what the remit (domain of responsibility) of dialogue models and dialogue managers, NLU (Natural Language Understanding) modules and NLG (Natural Language Generation) is, and what type of semantic information is constructed and used by these modules, within a model for a dialogue system (both human and artificial).

The following points were made:

* A traditional pipeline model of a dialogue system with a one-way information flow NLU -> dialogue manager -> NLG is insufficient for many reasons. In industry at least, this model is still very popular. In academia a more distributed approach to control in dialogue systems is emerging. 

* Nick Asher's example on legal responsibility of what someone says (for instance, in a court room) is interesting for semantics in a dialogue system, and the remit of NLU- it might include very complex things like commitments. If this is true, then does it make sense to just have all this complex reasoning in the dialogue manager/model, and not directly in the semantics?

* A few of us had some notion that a pre-defined goal for NLG is not necessarily a complete one. Cognitively this is realistic as people often generate these on the fly as they are talking (repairs, increments, extensions). Dialogue systems generally don't allow this.

* A blackboard architecture with expert modules doing work which consult each other may be an interesting direction to take for dialogue systems.

* We talked about multi-modal semantics in a dialogue system and how to combine meanings. Casey Kennington is working on multi-modal fusion of gesture and speech for meaning in a reference domain


