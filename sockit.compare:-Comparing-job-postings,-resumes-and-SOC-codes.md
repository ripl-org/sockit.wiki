The `sockit compare` command performs pairwise distance comparisons in skill
space between any combination of job postings, resumes, and SOC codes.
Similarity is defined as the inverse of distance, and can be calculated
using cosine distance (default), Euclidean distance, Manhattan distance,
or [Kullback–Leibler](https://en.wikipedia.org/wiki/Kullback%E2%80%93Leibler_divergence)
divergence.

As an example, consider the comparison of the teacher job posting to both the
teacher resume and paralegal resume from above. The teacher job and teacher
resume are closer (cosine similarity of 0.876) than the teacher job and paralegal
resume (cosine similarity of 0.003), or the teacher resume and paralegal resume
(cosine similarity of 0.011).

    $ sockit compare --job test/job/teacher.txt --resume test/resume/teacher.txt test/resume/paralegal.docx
    {
      "comparison_type": "job-resume",
      "similarity_method": "cosine",
      "similarity_score": 0.8755169438371674,
      "source1": {
        "NonSkills": [
          "Benefits",
          "Dental Insurance",
          "EEO",
          "Family Leave",
          "PTO",
          "Retirement"
        ],
        "Skills": {
          "Elementary Education": 1,
          "Teaching": 9,
          "Budgeting": 1,
          "Management": 1,
          "Strategy": 1,
          "Planning": 2,
          "Organization Skills": 1,
          "Rapport Building": 1,
          "Communication": 2,
          "Verbal Communication": 1,
          "Flexibility": 1,
          "Leadership": 1,
          "Recruiting": 1,
          "Memorization": 1
        },
        "Occupations": [
          {
            "soc": "252022",
            "soc_title": "Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9010621631252537
          },
          {
            "soc": "252031",
            "soc_title": "Secondary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8958646477575134
          },
          {
            "soc": "252023",
            "soc_title": "Career/Technical Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8956253351437766
          },
          {
            "soc": "253099",
            "soc_title": "Teacher/Instructor",
            "similarity_method": "cosine",
            "similarity_score": 0.8953904899144234
          },
          {
            "soc": "253031",
            "soc_title": "Substitute Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8953904899144234
          },
          {
            "soc": "252021",
            "soc_title": "Elementary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.892269683958983
          },
          {
            "soc": "251123",
            "soc_title": "English Language and Literature Instructor (Postsecondary)",
            "similarity_method": "cosine",
            "similarity_score": 0.8868772720803055
          },
          {
            "soc": "252012",
            "soc_title": "Kindergarten Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8760410476027636
          },
          {
            "soc": "251122",
            "soc_title": "Communications Instructor (Postsecondary)",
            "similarity_method": "cosine",
            "similarity_score": 0.8597341667785652
          },
          {
            "soc": "252011",
            "soc_title": "Preschool Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8509066927808382
          }
        ]
      },
      "source2": {
        "Zipcode": [],
        "Education": [
          {
            "degree": 17,
            "school": "Rutgers University-New Brunswick",
            "years": [
              2015
            ],
            "fields_of_study": "Reading|360116"
          },
          {
            "degree": 16,
            "school": "Rutgers University-New Brunswick",
            "years": [
              2013
            ],
            "fields_of_study": "Curriculum and Instruction|130301"
          }
        ],
        "Experience": [
          {
            "socs": [
              "252021"
            ],
            "raw_titles": [
              "elementary teacher"
            ],
            "titles": [
              "Elementary School Teacher"
            ],
            "years": [
              2015,
              2017
            ],
            "dates": [
              "2015-07",
              "2017-07"
            ],
            "current": false
          },
          {
            "socs": [
              "252021"
            ],
            "raw_titles": [
              "elementary teacher"
            ],
            "titles": [
              "Elementary School Teacher"
            ],
            "years": [
              2017,
              2019
            ],
            "dates": [
              "2017-08",
              "2019-09"
            ],
            "current": false
          }
        ],
        "Skills": [
          "Teaching",
          "Teaching",
          "Strategy",
          "Teaching",
          "Teaching",
          "Teamwork",
          "Accuracy",
          "Teaching",
          "Teaching",
          "Supervision"
        ],
        "Occupations": [
          {
            "soc": "252022",
            "soc_title": "Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9639043701469951
          },
          {
            "soc": "252023",
            "soc_title": "Career/Technical Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9615698567756163
          },
          {
            "soc": "252031",
            "soc_title": "Secondary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9589909075544857
          },
          {
            "soc": "253031",
            "soc_title": "Substitute Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9584682690471396
          },
          {
            "soc": "253099",
            "soc_title": "Teacher/Instructor",
            "similarity_method": "cosine",
            "similarity_score": 0.9584682690471396
          },
          {
            "soc": "251123",
            "soc_title": "English Language and Literature Instructor (Postsecondary)",
            "similarity_method": "cosine",
            "similarity_score": 0.9506646923936137
          },
          {
            "soc": "252021",
            "soc_title": "Elementary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9452251904925135
          },
          {
            "soc": "252012",
            "soc_title": "Kindergarten Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9349980849422375
          },
          {
            "soc": "272032",
            "soc_title": "Choreographer",
            "similarity_method": "cosine",
            "similarity_score": 0.9050626095282028
          },
          {
            "soc": "252011",
            "soc_title": "Preschool Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8981121802847485
          }
        ]
      }
    }
    {
      "comparison_type": "job-resume",
      "similarity_method": "cosine",
      "similarity_score": 0.003324381250192854,
      "source1": {
        "NonSkills": [
          "Benefits",
          "Dental Insurance",
          "EEO",
          "Family Leave",
          "PTO",
          "Retirement"
        ],
        "Skills": {
          "Elementary Education": 1,
          "Teaching": 9,
          "Budgeting": 1,
          "Management": 1,
          "Strategy": 1,
          "Planning": 2,
          "Organization Skills": 1,
          "Rapport Building": 1,
          "Communication": 2,
          "Verbal Communication": 1,
          "Flexibility": 1,
          "Leadership": 1,
          "Recruiting": 1,
          "Memorization": 1
        },
        "Occupations": [
          {
            "soc": "252022",
            "soc_title": "Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9010621631252537
          },
          {
            "soc": "252031",
            "soc_title": "Secondary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8958646477575134
          },
          {
            "soc": "252023",
            "soc_title": "Career/Technical Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8956253351437766
          },
          {
            "soc": "253099",
            "soc_title": "Teacher/Instructor",
            "similarity_method": "cosine",
            "similarity_score": 0.8953904899144234
          },
          {
            "soc": "253031",
            "soc_title": "Substitute Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8953904899144234
          },
          {
            "soc": "252021",
            "soc_title": "Elementary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.892269683958983
          },
          {
            "soc": "251123",
            "soc_title": "English Language and Literature Instructor (Postsecondary)",
            "similarity_method": "cosine",
            "similarity_score": 0.8868772720803055
          },
          {
            "soc": "252012",
            "soc_title": "Kindergarten Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8760410476027636
          },
          {
            "soc": "251122",
            "soc_title": "Communications Instructor (Postsecondary)",
            "similarity_method": "cosine",
            "similarity_score": 0.8597341667785652
          },
          {
            "soc": "252011",
            "soc_title": "Preschool Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8509066927808382
          }
        ]
      },
      "source2": {
        "Zipcode": [
          "07928"
        ],
        "Education": [
          {
            "degree": 14,
            "school": "Essex County College",
            "years": [],
            "fields_of_study": []
          }
        ],
        "Experience": [
          {
            "socs": [
              "232011"
            ],
            "raw_titles": [
              "paralegal"
            ],
            "titles": [
              "Paralegal or Legal Assistant"
            ],
            "years": [
              2009
            ],
            "dates": [],
            "current": true
          },
          {
            "socs": [
              "111021",
              "431011"
            ],
            "raw_titles": [
              "office manager"
            ],
            "titles": [
              "Operations Manager",
              "Supervisor of Office and Administrative Support Workers"
            ],
            "years": [
              2016
            ],
            "dates": [],
            "current": false
          },
          {
            "socs": [
              "232011"
            ],
            "raw_titles": [
              "paralegal"
            ],
            "titles": [
              "Paralegal or Legal Assistant"
            ],
            "years": [
              2007,
              2009
            ],
            "dates": [],
            "current": true
          },
          {
            "socs": [
              "436014",
              "436014"
            ],
            "raw_titles": [
              "secretary",
              "administrative assistant"
            ],
            "titles": [
              "Secretary or Administrative Assistant",
              "Secretary or Administrative Assistant"
            ],
            "years": [
              2000,
              2007
            ],
            "dates": [],
            "current": false
          }
        ],
        "Skills": [
          "Law",
          "Law",
          "Administration",
          "Law",
          "Human Resources",
          "Scheduling",
          "Writing",
          "Clerical",
          "Law",
          "Invoicing",
          "Teamwork",
          "Collections",
          "Law",
          "Law",
          "Law",
          "Law",
          "Management",
          "Law",
          "Prioritization",
          "Administration"
        ],
        "Occupations": [
          {
            "soc": "231012",
            "soc_title": "Judicial Law Clerk",
            "similarity_method": "cosine",
            "similarity_score": 0.9193721726255863
          },
          {
            "soc": "231011",
            "soc_title": "Lawyer",
            "similarity_method": "cosine",
            "similarity_score": 0.893130536615758
          },
          {
            "soc": "231023",
            "soc_title": "Judge/Magistrate Judge/Magistrate",
            "similarity_method": "cosine",
            "similarity_score": 0.8443773063109455
          },
          {
            "soc": "436012",
            "soc_title": "Legal Secretary or Administrative Assistant",
            "similarity_method": "cosine",
            "similarity_score": 0.8442140949451239
          },
          {
            "soc": "232011",
            "soc_title": "Paralegal or Legal Assistant",
            "similarity_method": "cosine",
            "similarity_score": 0.8351859871092421
          },
          {
            "soc": "434031",
            "soc_title": "Court/Municipal/License Clerk",
            "similarity_method": "cosine",
            "similarity_score": 0.6947654396926227
          },
          {
            "soc": "333011",
            "soc_title": "Bailiff",
            "similarity_method": "cosine",
            "similarity_score": 0.6331084508720763
          },
          {
            "soc": "232099",
            "soc_title": "Legal Support Worker",
            "similarity_method": "cosine",
            "similarity_score": 0.6071391438130904
          },
          {
            "soc": "231021",
            "soc_title": "Administrative Law Judge/Adjudicator/Hearing Officer",
            "similarity_method": "cosine",
            "similarity_score": 0.5225050757221177
          },
          {
            "soc": "394011",
            "soc_title": "Embalmer",
            "similarity_method": "cosine",
            "similarity_score": 0.49082911254620587
          }
        ]
      }
    }
    {
      "comparison_type": "resume-resume",
      "similarity_method": "cosine",
      "similarity_score": 0.011015567732122644,
      "source1": {
        "Zipcode": [],
        "Education": [
          {
            "degree": 17,
            "school": "Rutgers University-New Brunswick",
            "years": [
              2015
            ],
            "fields_of_study": "Reading|360116"
          },
          {
            "degree": 16,
            "school": "Rutgers University-New Brunswick",
            "years": [
              2013
            ],
            "fields_of_study": "Curriculum and Instruction|130301"
          }
        ],
        "Experience": [
          {
            "socs": [
              "252021"
            ],
            "raw_titles": [
              "elementary teacher"
            ],
            "titles": [
              "Elementary School Teacher"
            ],
            "years": [
              2015,
              2017
            ],
            "dates": [
              "2015-07",
              "2017-07"
            ],
            "current": false
          },
          {
            "socs": [
              "252021"
            ],
            "raw_titles": [
              "elementary teacher"
            ],
            "titles": [
              "Elementary School Teacher"
            ],
            "years": [
              2017,
              2019
            ],
            "dates": [
              "2017-08",
              "2019-09"
            ],
            "current": false
          }
        ],
        "Skills": [
          "Teaching",
          "Teaching",
          "Strategy",
          "Teaching",
          "Teaching",
          "Teamwork",
          "Accuracy",
          "Teaching",
          "Teaching",
          "Supervision"
        ],
        "Occupations": [
          {
            "soc": "252022",
            "soc_title": "Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9639043701469951
          },
          {
            "soc": "252023",
            "soc_title": "Career/Technical Middle School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9615698567756163
          },
          {
            "soc": "252031",
            "soc_title": "Secondary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9589909075544857
          },
          {
            "soc": "253031",
            "soc_title": "Substitute Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9584682690471396
          },
          {
            "soc": "253099",
            "soc_title": "Teacher/Instructor",
            "similarity_method": "cosine",
            "similarity_score": 0.9584682690471396
          },
          {
            "soc": "251123",
            "soc_title": "English Language and Literature Instructor (Postsecondary)",
            "similarity_method": "cosine",
            "similarity_score": 0.9506646923936137
          },
          {
            "soc": "252021",
            "soc_title": "Elementary School Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9452251904925135
          },
          {
            "soc": "252012",
            "soc_title": "Kindergarten Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.9349980849422375
          },
          {
            "soc": "272032",
            "soc_title": "Choreographer",
            "similarity_method": "cosine",
            "similarity_score": 0.9050626095282028
          },
          {
            "soc": "252011",
            "soc_title": "Preschool Teacher",
            "similarity_method": "cosine",
            "similarity_score": 0.8981121802847485
          }
        ]
      },
      "source2": {
        "Zipcode": [
          "07928"
        ],
        "Education": [
          {
            "degree": 14,
            "school": "Essex County College",
            "years": [],
            "fields_of_study": []
          }
        ],
        "Experience": [
          {
            "socs": [
              "232011"
            ],
            "raw_titles": [
              "paralegal"
            ],
            "titles": [
              "Paralegal or Legal Assistant"
            ],
            "years": [
              2009
            ],
            "dates": [],
            "current": true
          },
          {
            "socs": [
              "111021",
              "431011"
            ],
            "raw_titles": [
              "office manager"
            ],
            "titles": [
              "Operations Manager",
              "Supervisor of Office and Administrative Support Workers"
            ],
            "years": [
              2016
            ],
            "dates": [],
            "current": false
          },
          {
            "socs": [
              "232011"
            ],
            "raw_titles": [
              "paralegal"
            ],
            "titles": [
              "Paralegal or Legal Assistant"
            ],
            "years": [
              2007,
              2009
            ],
            "dates": [],
            "current": true
          },
          {
            "socs": [
              "436014",
              "436014"
            ],
            "raw_titles": [
              "secretary",
              "administrative assistant"
            ],
            "titles": [
              "Secretary or Administrative Assistant",
              "Secretary or Administrative Assistant"
            ],
            "years": [
              2000,
              2007
            ],
            "dates": [],
            "current": false
          }
        ],
        "Skills": [
          "Law",
          "Law",
          "Administration",
          "Law",
          "Human Resources",
          "Scheduling",
          "Writing",
          "Clerical",
          "Law",
          "Invoicing",
          "Teamwork",
          "Collections",
          "Law",
          "Law",
          "Law",
          "Law",
          "Management",
          "Law",
          "Prioritization",
          "Administration"
        ],
        "Occupations": [
          {
            "soc": "231012",
            "soc_title": "Judicial Law Clerk",
            "similarity_method": "cosine",
            "similarity_score": 0.9193721726255863
          },
          {
            "soc": "231011",
            "soc_title": "Lawyer",
            "similarity_method": "cosine",
            "similarity_score": 0.893130536615758
          },
          {
            "soc": "231023",
            "soc_title": "Judge/Magistrate Judge/Magistrate",
            "similarity_method": "cosine",
            "similarity_score": 0.8443773063109455
          },
          {
            "soc": "436012",
            "soc_title": "Legal Secretary or Administrative Assistant",
            "similarity_method": "cosine",
            "similarity_score": 0.8442140949451239
          },
          {
            "soc": "232011",
            "soc_title": "Paralegal or Legal Assistant",
            "similarity_method": "cosine",
            "similarity_score": 0.8351859871092421
          },
          {
            "soc": "434031",
            "soc_title": "Court/Municipal/License Clerk",
            "similarity_method": "cosine",
            "similarity_score": 0.6947654396926227
          },
          {
            "soc": "333011",
            "soc_title": "Bailiff",
            "similarity_method": "cosine",
            "similarity_score": 0.6331084508720763
          },
          {
            "soc": "232099",
            "soc_title": "Legal Support Worker",
            "similarity_method": "cosine",
            "similarity_score": 0.6071391438130904
          },
          {
            "soc": "231021",
            "soc_title": "Administrative Law Judge/Adjudicator/Hearing Officer",
            "similarity_method": "cosine",
            "similarity_score": 0.5225050757221177
          },
          {
            "soc": "394011",
            "soc_title": "Embalmer",
            "similarity_method": "cosine",
            "similarity_score": 0.49082911254620587
          }
        ]
      }
    }

