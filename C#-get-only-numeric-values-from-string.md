To get just the numbers from a string

**string resultString = Regex.Match(subjectString, @"\d+").Value;**

E. g.


string subjectString = "abc12345";

string resultString = Regex.Match(subjectString, @"\d+").Value;

resultString is 12345;
