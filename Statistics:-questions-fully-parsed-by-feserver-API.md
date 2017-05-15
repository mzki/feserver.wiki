## Motivation

[The web site](http://www.fe-siken.com) which serves F.E. questions may contain some images for each question.
`feserver` don't parse these images. The questions containing images are not fully parsed.
**How many questions containing images and do not fully parsed**?

## Result

I measured the number of the question containing some images.
the result is shown below.

* The number of questions with image for each year. 

| year| season| image count| image rate| tech rate| manage rate| strategy rate| err count |
|  --- | --- | --- | --- | --- | --- | --- |--- |
| 13| haru| 18/80| 0.23| 0.16| 0.06| 0.00| 0 |
| 13| aki| 12/80| 0.15| 0.10| 0.05| 0.00| 0 |
| 14| haru| 21/80| 0.26| 0.17| 0.09| 0.00| 0 |
| 14| aki| 17/80| 0.21| 0.12| 0.09| 0.00| 0 |
| 15| haru| 19/80| 0.24| 0.16| 0.07| 0.00| 0 |
| 15| aki| 17/80| 0.21| 0.16| 0.05| 0.00| 0 |
| 16| haru| 15/80| 0.19| 0.14| 0.05| 0.00| 0 |
| 16| aki| 20/80| 0.25| 0.15| 0.10| 0.00| 0 |
| 17| haru| 16/80| 0.20| 0.15| 0.05| 0.00| 0 |
| 17| aki| 17/80| 0.21| 0.15| 0.06| 0.00| 0 |
| 18| haru| 26/80| 0.33| 0.21| 0.11| 0.00| 0 |
| 18| aki| 23/80| 0.29| 0.20| 0.09| 0.00| 0 |
| 19| haru| 14/80| 0.17| 0.10| 0.07| 0.00| 0 |
| 19| aki| 18/80| 0.23| 0.17| 0.05| 0.00| 0 |
| 20| haru| 22/80| 0.28| 0.12| 0.15| 0.00| 0 |
| 20| aki| 22/80| 0.28| 0.16| 0.11| 0.00| 0 |
| 21| haru| 14/80| 0.17| 0.10| 0.07| 0.00| 0 |
| 21| aki| 16/80| 0.20| 0.11| 0.09| 0.00| 0 |
| 22| haru| 20/80| 0.25| 0.17| 0.07| 0.00| 0 |
| 22| aki| 21/80| 0.26| 0.19| 0.07| 0.00| 0 |
| 23| haru| 0/80| 0.00| 0.00| 0.00| 0.00| 0 |
| 23| aki| 16/80| 0.20| 0.14| 0.06| 0.00| 0 |
| 24| haru| 14/80| 0.17| 0.09| 0.09| 0.00| 0 |
| 24| aki| 14/80| 0.17| 0.12| 0.05| 0.00| 0 |
| 25| haru| 22/80| 0.28| 0.23| 0.05| 0.00| 0 |
| 25| aki| 15/80| 0.19| 0.10| 0.09| 0.00| 0 |
| 26| haru| 15/80| 0.19| 0.09| 0.10| 0.00| 0 |
| 26| aki| 13/80| 0.16| 0.09| 0.07| 0.00| 0 |
| 27| haru| 13/80| 0.16| 0.12| 0.04| 0.00| 0 |
| 27| aki| 15/80| 0.19| 0.11| 0.07| 0.00| 0 |
| 28| haru| 10/80| 0.12| 0.10| 0.03| 0.00| 0 |
| 28| aki| 22/80| 0.28| 0.17| 0.10| 0.00| 0 |
| 29| haru| 17/80| 0.21| 0.16| 0.05| 0.00| 0 |
| 29| aki| 0/80| 0.00| 0.00| 0.00| 0.00| 0 |
  
| *total result* | *image count*| *image rate* | *tech rate* | *manage rate* | *strategy rate* |
| --- | --- | --- | --- | --- | --- |
|  - | 554/2720| 0.20| 0.13| 0.07| 0.00 |

* The distributions for question segment.  

| segment | questions |	questions with image |	questions without image | rate in questions without image |
| --- | --- | --- | --- | --- |
| tech	 | 50 | 10.4 | 39.6 |0.62 |
| manage | 10 | 5.6  | 4.4  |0.07 |
| strategy | 20 | 0 | 20 | 0.31 |
| all | 80 | 16 | 64 | 1 | 

## Conclusion

The result shows:

* about 20% of the F.E. questions do not fully parsed.
* In other words, **about 80% of all the questions can be fully parsed!**
* about 62% in the questions without image is tech-question.   
* about 7% in the questions without image is manage-question.   
* about 31% in the questions without image is strategy-question.   