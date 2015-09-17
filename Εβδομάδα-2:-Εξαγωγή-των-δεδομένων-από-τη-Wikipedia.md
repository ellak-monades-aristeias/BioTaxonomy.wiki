#Εξαγωγή των δεδομένων από τη Wikipedia  
02/09/2015 - 08/09/2015 
***

##Λεπτομέρειες για τα έμβια όντα
Η εξαγωγή των δεδομένων θα γίνει με [SPARQL](http://www.w3.org/TR/rdf-sparql-query/) queries πάνω στη [DBpedia](http://wiki.dbpedia.org/), μια βάση δεδομένων που παρέχει τα δεδομένα της Wikipedia με δομημένο τρόπο ([παράδειγμα](http://dbpedia.org/page/Cat)).  
Για την εμφάνιση των περιλήψεων θα χρησιμοποιηθεί η javascript βιβλιοθήκη [wikipediajs](http://okfnlabs.org/wikipediajs/).  
Η λήψη ολόκληρης της σελίδας της wikipedia θα γίνει με επέκταση του plugin [wikiblurb](https://github.com/9bitStudios/wikiblurb).  

Δείτε παραδείγματα των SPARQL queries [εδώ](https://gist.github.com/faysvas/20590d84b025162aaca5).

##Ταξινόμηση των έμβιων όντων
Για τη ταξινόμηση των όντων ανά σημαντικότητα, προκειμένου να εμφανίζονται τα πιο σημαντικά/γνωστά μέλη μιας βαθμίδας χρησιμοποιήθηκε η σελίδα wikirank. 
Το query για τη λίστα των όντων είναι [αυτό](https://gist.github.com/faysvas/4825e3e66127dc5f7dca)