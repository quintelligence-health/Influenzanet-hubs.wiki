### MEDLINE/PubMed Explorer

The portal SearchPoint exhibits the clustered keywords of a query on the MEDLINE/PubMed open dataset, after searching for a keyword. This interactive visual tool helps to surface information we are looking for, avoiding the standard answer that is biased by definition. SearchPoint can be used in any language with any document set (public or private) that can be indexed, analyzed and visualized with this approach.

- designed to improve the search engine experience; the user provides further information to the search by interacting with the system by dragging a pointer over word clouds
- these word clouds are produced by cosine similarity to an "average" centred on the topics in each abstract of the set of selected papers, clustered using the k-means algorithm
- it can be used with any document set (public or private) that can be indexed, analyzed and visualized with this approach. 

The core system was developed by the AI Lab at the IJS and refocused by Quintelligence within the MIDAS project to analyze the MEDLINE dataset. It can be implemented in premises to work with proprietary data. It is currently available as Open Source under the BSD license. [Read more about the Search Point](https://github.com/quintelligence-health/SearchPoint)

![TDA](https://github.com/joaopitacosta/images/blob/master/SearchPoint.png)


### MeSH Headings Classifier

The MeSH Classifier is a tool developed by Quintelligence to classify free text with the latest MeSH Headings provided by NHS. It is based on the DMOZ classifier, learning over 80+ years of MEDLINE data, and over the MeSH tree with 16 major categories and a max of 13 levels of deepness. It provides all the classifying categories with position number and (cosine) similarity weight, with a slider and a number of max categories visible. It available through a web app and an API. 

- designed to classify free text of any nature with the classes of MeSH Headings where MEDLINE is based on, to which health professionals are familiar with MIDAS MeSH Classifier Demo
- it can classify articles that haven't yet been annotated by the NHS, or official WHO documents of interest
- it can also classify news articles and be used to monitor worldwide news based on the classification provided at the MeSH Headings  

The core system was developed by the AI Lab at the IJS and refocused by Quintelligence within the MIDAS project to use the MeSH Headings to classify free text. It can be implemented in premises to work with proprietary data. It is currently available as Open Source under the BSD license. [Read more about the MesH Classifier](https://github.com/quintelligence-health/medline_classifier)

![TDA](https://github.com/joaopitacosta/images/blob/master/MeSHClassifier.png)

Back to the [Influenzanet Hubs Documentation](https://github.com/quintelligence-health/Influenzanet-hubs/wiki)