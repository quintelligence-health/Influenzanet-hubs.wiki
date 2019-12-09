Use the search box and the filters to search the Influenzanet dataset with exactly what you are looking for. The filters permit the user to search in all the intake questionnaires and weekly surveys. To do this use the drop down filter (in the image) and select “survey.fever_abrupt” + “is” + “1” (encoding the answer "yes"). This can also be done by using directly the [Lucene Query Syntax](http://www.lucenetutorial.com/lucene-query-syntax.html) in the searchbox above with the input: “survey.fever_abrupt:1”. The difference between using the keywords and using the filter, is that keywords will subset Influenzanet by all the articles that mention them, sometimes not exactly matching the intakes reporting in full the topic assign to those keywords used.
We can also determine the time window for the chosen set, which is sometimes relevant when, e.g., we want to exclude information from a time period where the knowledge of a certain disease was confusing or even incorrect. Other examples of these are:

`intake.children:1" `

to sample all the surveys that report on the children input, and

`"survey.fever_abrupt:1" AND NOT "intake.chronic:0" `

to sample all the surveys reporting on abrupt fever not including the chronic diseased volunteers. We can also determine the time window for the chosen set, which is sometimes relevant when, e.g., we want to exclude information from a time period where the knowledge of a certain disease was confusing or even incorrect.

![Screenshot 1](https://github.com/joaopitacosta/images/blob/master/influenzanet1.png)

The subset then contains only the articles annotated with ”abrupt fever”. This is reflected in the bar chart of articles per year, and in the articles described in the list below the chart. Opening each one of them in the “+” sign one can see in detail all the meta information collected on each of the articles. After the user being satisfied with the search results, (s)he can save the search using the option above in order to build visualisation modules over that search in particular.

![Screenshot 3](https://github.com/joaopitacosta/images/blob/master/influenzanet2.png)

Back to the [Influenzanet exploratory dashboard](https://github.com/quintelligence-health/Influenzanet-hubs/wiki)