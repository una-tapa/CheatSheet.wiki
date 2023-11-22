In Liberty, a custom user registry can be configured in two ways:
(1) Configure Custom User Registry as a [Liberty feature.](https://www.ibm.com/docs/en/was-liberty/base?topic=liberty-developing-feature)
(2) Configure Custom User Registry using [bells-1.0 feature](https://openliberty.io/docs/21.0.0.10/reference/feature/bells-1.0.html) (Basic Extensions using Liberty Libraries 1.0)


Option (2) is closer to the tWAS approach, all you do is to put your CUR class in the classpath to see how it goes.  
It is good to use during the development of CUR for POC. 

Once the CUR class gets created, it can be converted into Liberty feature (Option 1) .  
[This blog page](https://blog.bmarwell.de/2022/06/10/developing-an-openliberty-feature.html) by the external blogger (Benjamin Marwell) is about creating a liberty feature step by step. 

[comment]: <> (This is a comment, it will not be included)
[comment]: <> (https://ibm-cloud.slack.com/archives/C324NP6H5/p1699884657460219)
[comment]: <> (The above is an internal Slack discussion.)