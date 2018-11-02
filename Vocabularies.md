# Vocabularies
Docodo uses vocabularies and stemmers for morphological search, that is to search all forms of the word. For example "teeth tooth" are different forms of one word. Simple forms can be ejected by stemmers, for complex forms and languages special vocabularies needed.\
Docodo uses vocabularies in its own format through the class Vocab. It has also some classes to prepare such vocabularies from different sources.\
You can use Docodo without vocabularies and stemmers at all or use just with stemmers (each vicabulary must have correspon ding stemmer). In the first case only "exact" search can be done, in the second only simple morphology will be added.
