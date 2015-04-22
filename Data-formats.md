## Formats to store and exchange files in (distributional) semantics
_Notes from OpenSpace discussion at IWCS 2015 London_

Motivation:
Often Word embeddings, spaces or vocabularies extracted from various corpora have been published together with the results they achieve in various evaluation tasks.
However, the published representations vary in their formats which makes it time-consuming to verify the results or use them for further research.
A (set of) common format(s) with an easy-to-use I/O library would ease the use and benefit the exchangeability of word representations amongst researcher and scientists working in Distributional Semantics.

Requirements:
suitable for archives, storage efficient, easy to use, efficient I/O, language independent, open, transferable, compatible

First Thoughts and Proposal:
We propose standard formats to store various objects which are frequently used in distributional semantics. 
A binary format using HDF5 and the human readable Matrix Market Exchange Formats for distributional information, and CONLL-X for corpora.
MME Formats (.mm) are text files of a certain format, either in coordination format for sparse matrices (only triples are stored) and the array format for dense matrices. (http://math.nist.gov/MatrixMarket/formats.html)
HDF5 allows to store and load huge objects (http://www.hdfgroup.org/HDF5/). HDF5 is a binary format which supports distributed computation and structuring of data in a storage, memory and I/O efficient manner.
This convention using these two approaches improves exchangeability and readibility while reducing the implementation and testing time. The following objects should be considered to be stored as a single or set of HDF5/MME files:

* **(Parsed) Corpus:**
     _Normally used CoNLL-X or some other CoNLL format (http://ilk.uvt.nl/conll/#dataformat)? Can we improve this with a binary format? e.g. saving it as HD5 using container and datasets?_  
     Extension:
     example.corpus.conllx; example.corpus.h5 

* **Vocabulary:**
     An ordered list of tokens resp tuples (e.g. biggrams, words, morphemes, POS tagged words, etc...) ordered after frequency.  
     Format:  
     _lexical POS frequency_  
     Example:  
     _laptop NN 4020_  
     _dream NN 3002_  
     _..._  
     Extension: example.voc.mm; example.voc.h5

* **Index:**
      A mapping of a token to an index (of the row or column in the space).  
      Format:  
      _lexical POS ID_  
      Example:  
      _laptop NN 1_  
      _dream NN 2_  
      _..._  
      Extension: example.dex.mm; example.dex.h5

* **Word embeddings or Semantic representations:**
      Word embeddings are real-numbered or complex-numbered vectors or matrices or tensors  
      Format:  
      _[a_1 .... a_n]_  
      Example:  
      _0.723+i0.23 ... 0.321+i0.5443_  
      _0.321+i0.000 ... 0.21+i0.12323_  
      _..._  
      Extension: example.lex.mm; example.lex.h5

* **Semantic Space:**
       (Direct or indirect) mapping between tokens and word embeddings. This is easily achieved combining an index object with a space object.
        Internally this can be captured with a single dictionary as data structure or dictionary which maps lexicals to row IDs/column IDs of a space.

* **(Distributional) Spaces:**
      Stacking (concatenation) of semantic representations. Are the representations vectors the space is represented by a matrix.
       Are the representation matrices or higher order the space is given by an 'ordered' set of tensors.
These spaces can be sparse or dense.

**Compatibility:**
The compatibility with common NLP libraries is given by adding human-readable formats. 
GenSin (reads and transfers to MM), NLTK (reads CoNLL-X), DISSECT


If necessary this should provide scripts to transfer them from the human-readable formats to the HDF5 binary format. Other formats are:
* C-LDA Blei format
* word2vec format
* Glove format
* GoogleVectors
* Numpy matrices
* MME formats


Other methods to consider:
Compare vocabularies and spaces (Do they have they same words)
Check if a vocabulary/index/dictionary has all the word representations needed to evaluate against one of the common data sets (or a given evaluation vocabulary).


_Request for comment: What other formats are used? Which internal structure should the HDF5 files follow? Maybe all different objects (index, space etc) should be part of a single HDF5 formatted file using HDF5 groups? Other methods that are useful when working with distributional data? Create some use cases and scenarios._