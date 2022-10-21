# Job postings

Job postings are parsed by line and lines that contain non-skill information
such as benefits or EEO language are suppressed, while all remaining lines
are scanned with a prefix tree for skill keywords. The resulting skills
vector is used to determine the SOC codes of the closest 10 occupations
in the SOC-skill matrix.

The `test` directory contains three sample job postings (in a variety of
input formats) that illustrate this, shown below.

## Job posting example #1: teacher

    $ sockit parse --type job --input test/job/teacher.txt
    {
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
    }

## Job posting example #2: production supervisor

    $ sockit parse --type job --input test/job/supervisor.html
    {
      "NonSkills": [],
      "Skills": {
        "Production": 7,
        "Supervision": 2,
        "Communication": 1,
        "Manufacturing": 2,
        "Leadership": 2,
        "Safety": 3,
        "Scheduling": 1,
        "Impact": 1,
        "Performance Management": 1,
        "Coaching": 1,
        "Continuous Improvement": 1,
        "Management": 1,
        "Problem Solving": 1,
        "Digital Literacy": 1,
        "Engineering": 2,
        "Innovative": 1
      },
      "Occupations": [
        {
          "soc": "519011",
          "soc_title": "Chemical Equipment Operator",
          "similarity_method": "cosine",
          "similarity_score": 0.775256862218628
        },
        {
          "soc": "113051",
          "soc_title": "Industrial Production Manager",
          "similarity_method": "cosine",
          "similarity_score": 0.7312797700423295
        },
        {
          "soc": "519151",
          "soc_title": "Photographic Processing Machine Operator",
          "similarity_method": "cosine",
          "similarity_score": 0.7068509444506907
        },
        {
          "soc": "514072",
          "soc_title": "Molding, Coremaking, and Casting Machine Operator",
          "similarity_method": "cosine",
          "similarity_score": 0.7051749724719322
        },
        {
          "soc": "519162",
          "soc_title": "Computer Numerically Controlled Tool Programmer",
          "similarity_method": "cosine",
          "similarity_score": 0.7045029262621364
        },
        {
          "soc": "519199",
          "soc_title": "Production Worker",
          "similarity_method": "cosine",
          "similarity_score": 0.7041462893756343
        },
        {
          "soc": "173026",
          "soc_title": "Industrial Engineering Technologist/Technician",
          "similarity_method": "cosine",
          "similarity_score": 0.6969439133123521
        },
        {
          "soc": "274011",
          "soc_title": "Audio/Video Technician",
          "similarity_method": "cosine",
          "similarity_score": 0.6827142208303139
        },
        {
          "soc": "512099",
          "soc_title": "Assembler/Fabricator",
          "similarity_method": "cosine",
          "similarity_score": 0.6770377650942337
        },
        {
          "soc": "516091",
          "soc_title": "Synthetic and Glass Fibers Extruding and Forming Machine Operator",
          "similarity_method": "cosine",
          "similarity_score": 0.6493041950397015
        }
      ]
    }

## Job posting example #3: paralegal

    $ sockit parse --type job --input test/job/paralegal.pdf
    {
      "NonSkills": [
        "401(k)",
        "Benefits",
        "Dental Insurance",
        "Family Leave",
        "Health Insurance",
        "Retirement",
        "Vision Insurance"
      ],
      "Skills": {
        "Law": 8,
        "Supervision": 1,
        "Communication": 1,
        "Work Ethic": 1,
        "Initiative": 1,
        "Accuracy": 1,
        "Digital Literacy": 2,
        "Microsoft Excel": 1,
        "Management": 1,
        "Software": 1,
        "Scheduling": 2,
        "Insurance": 1
      },
      "Occupations": [
        {
          "soc": "231012",
          "soc_title": "Judicial Law Clerk",
          "similarity_method": "cosine",
          "similarity_score": 0.8954931172040619
        },
        {
          "soc": "231011",
          "soc_title": "Lawyer",
          "similarity_method": "cosine",
          "similarity_score": 0.8722363919438847
        },
        {
          "soc": "231023",
          "soc_title": "Judge/Magistrate Judge/Magistrate",
          "similarity_method": "cosine",
          "similarity_score": 0.8359348628973778
        },
        {
          "soc": "232011",
          "soc_title": "Paralegal or Legal Assistant",
          "similarity_method": "cosine",
          "similarity_score": 0.812128222097694
        },
        {
          "soc": "436012",
          "soc_title": "Legal Secretary or Administrative Assistant",
          "similarity_method": "cosine",
          "similarity_score": 0.7909703647820402
        },
        {
          "soc": "434031",
          "soc_title": "Court/Municipal/License Clerk",
          "similarity_method": "cosine",
          "similarity_score": 0.6946404363801796
        },
        {
          "soc": "333011",
          "soc_title": "Bailiff",
          "similarity_method": "cosine",
          "similarity_score": 0.677993696294183
        },
        {
          "soc": "232099",
          "soc_title": "Legal Support Worker",
          "similarity_method": "cosine",
          "similarity_score": 0.5866953359524777
        },
        {
          "soc": "231021",
          "soc_title": "Administrative Law Judge/Adjudicator/Hearing Officer",
          "similarity_method": "cosine",
          "similarity_score": 0.5370110918378945
        },
        {
          "soc": "394011",
          "soc_title": "Embalmer",
          "similarity_method": "cosine",
          "similarity_score": 0.5210086208454904
        }
      ]
    }

## Resumes

Resumes are segmented into groups of lines that occur after predefined
section headers, which come from a manually curated list in
`sockit/data/resume_headers.json`. Zipcodes are parsed from 5-digit
numbers in the contact section; post-secondary school names, degree
types, and fields of study are parsed from the education section;
skill keywords, job titles, SOC codes, month/year ranges, and total
years of experience are parsed from the experience section; and
skill keywords are parsed from the skills section. The ordering
of the parsed skill keywords is retained in the results, since it
may contain information about recency or importance of skills.

The `test` directory contains three sample resumes (in a variety of
input formats) that illustrate this, shown below, which also
correspond to the job posting examples from above.

## Resume example #1: teacher

    $ sockit parse --type resume --input test/resume/teacher.txt
    {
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

## Resume example #2: production supervisor

    $ sockit parse --type resume --input test/resume/supervisor.pdf
    {
      "Zipcode": [],
      "Education": [],
      "Experience": [
        {
          "socs": [
            "331011",
            "331012",
            "391013",
            "411011"
          ],
          "raw_titles": [
            "shift supervisor"
          ],
          "titles": [
            "Supervisor of Correctional Officers",
            "Supervisor of Police and Detectives",
            "Supervisor of Gambling Services Worker",
            "Supervisor of Retail Sales Worker"
          ],
          "years": [
            2009,
            2012
          ],
          "dates": [
            "2009-06",
            "2012-09"
          ],
          "current": false
        },
        {
          "socs": [
            "511011"
          ],
          "raw_titles": [
            "production supervisor"
          ],
          "titles": [
            "Supervisor of Production and Operating Workers"
          ],
          "years": [
            2013
          ],
          "dates": [
            "2013-03"
          ],
          "current": true
        }
      ],
      "Skills": [
        "Production",
        "Supervision",
        "Safety",
        "Quality Assurance",
        "Teamwork",
        "Human Resources",
        "Employee Relations",
        "Evaluating",
        "Onboarding",
        "Leadership",
        "Supply Chain",
        "Management",
        "Decision Making",
        "Problem Solving",
        "Budgeting",
        "Active Listening"
      ],
      "Occupations": [
        {
          "soc": "131075",
          "soc_title": "Labor Relations Specialist",
          "similarity_method": "cosine",
          "similarity_score": 0.4393738636670058
        },
        {
          "soc": "113051",
          "soc_title": "Industrial Production Manager",
          "similarity_method": "cosine",
          "similarity_score": 0.34220442971153875
        },
        {
          "soc": "511011",
          "soc_title": "Supervisor of Production and Operating Workers",
          "similarity_method": "cosine",
          "similarity_score": 0.33411391475481067
        },
        {
          "soc": "451011",
          "soc_title": "Supervisor of Farming, Fishing, and Forestry Workers",
          "similarity_method": "cosine",
          "similarity_score": 0.3302419057660857
        },
        {
          "soc": "113121",
          "soc_title": "Human Resources Manager",
          "similarity_method": "cosine",
          "similarity_score": 0.3182588989906222
        },
        {
          "soc": "119031",
          "soc_title": "Preschool and Daycare Administrator",
          "similarity_method": "cosine",
          "similarity_score": 0.30788365918428906
        },
        {
          "soc": "531042",
          "soc_title": "Supervisor of Helpers, Laborers, and Material Movers",
          "similarity_method": "cosine",
          "similarity_score": 0.3076227364941526
        },
        {
          "soc": "552012",
          "soc_title": "Supervisor of Weapons Specialists",
          "similarity_method": "cosine",
          "similarity_score": 0.3038269028990095
        },
        {
          "soc": "552011",
          "soc_title": "Supervisor of Air Crew Members",
          "similarity_method": "cosine",
          "similarity_score": 0.3038269028990095
        },
        {
          "soc": "552013",
          "soc_title": "Supervisor of Tactical Operations Specialists",
          "similarity_method": "cosine",
          "similarity_score": 0.3037891222839342
        }
      ]
    }

## Resume example #3: paralegal

    $ sockit parse --type resume --input test/resume/paralegal.docx
    {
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
