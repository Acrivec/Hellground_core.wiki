# Gm surveys

## Contents

- [surveyid](#surveyid)
- [AppropriateAnswer](#AppropriateAnswer)
- [Understandability](#Understandability)
- [GMRating](#GMRating)
- [ResponseTime](#ResponseTime)
- [OverallGMExperience](#OverallGMExperience)
- [comment](#comment)

**The \`gm_surveys\` table**

*Schema Last Modified: Rev 1090 - Schema Verified: Rev 1374*

  
**Structure**

|                                             |            |                |         |          |             |                |                                                                                             |
|---------------------------------------------|------------|----------------|---------|----------|-------------|----------------|---------------------------------------------------------------------------------------------|
| **Field**                                   | **Type**   | **Attributes** | **Key** | **Null** | **Default** | **Extra**      | **Comment**                                                                                 |
| [surveyid](#surveyid)                       | int(10)    | signed         | PRI     | NO       | NULL        | Auto increment |                                                                                             |
| [AppropriateAnswer](#AppropriateAnswer)     | tinyint(3) | unsigned       |         | NO       | 0           |                | Did the GM provide an appropriate answer or solution to your question/problem?              |
| [Understandability](#Understandability)     | tinyint(3) | unsigned       |         | NO       | 0           |                | How easy was it to understand and/or follow the information provided?                       |
| [GMRating](#GMRating)                       | tinyint(3) | unsigned       |         | NO       | 0           |                | Was the GM knowledgeable, respectful and empathetic during your interactions?               |
| [ResponseTime](#ResponseTime)               | tinyint(3) | unsigned       |         | NO       | 0           |                | How would you rate the response time to address your petition?                              |
| [OverallGMExperience](#OverallGMExperience) | tinyint(3) | unsigned       |         | NO       | 0           |                | How would you rate the overall experience with the GM that assisted you with your petition? |
| [comment](#comment)                         | longtext   |                |         | YES      | NULL        |                |                                                                                             |

  
**Description of the fields**

#### <span id="surveyid">surveyid</span>

*This field has no description yet.*

#### <span id="AppropriateAnswer">AppropriateAnswer</span>

*This field has no description yet.*

#### <span id="Understandability">Understandability</span>

*This field has no description yet.*

#### <span id="GMRating">GMRating</span>

*This field has no description yet.*

#### <span id="ResponseTime">ResponseTime</span>

*This field has no description yet.*

#### <span id="OverallGMExperience">OverallGMExperience</span>

*This field has no description yet.*

#### <span id="comment">comment</span>

*This field has no description yet.*
