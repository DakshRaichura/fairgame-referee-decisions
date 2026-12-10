# FairGame: Measuring referee decisions in European football

QST843 group project by Team 1. We used 63,382 league games from 14 European leagues (2012/13 to 2025/26) and 3,961 StatsBomb matches to test whether referees treat teams fairly, using PySpark on Dataproc and machine learning.

## Team

| Name | Stage 1 question | Stage 2 work |
|---|---|---|
| Devansh Vajpayee | Q1: home advantage in cards | ML-1: expected-cards model |
| Daksh Raichura | Q2: Fergie time (added time) | ML-2: referee review list |
| Khoi | Q3: crowd effect (COVID natural experiment) | ML-4: crowd size vs refereeing |
| Mahesh | Q4: referee consistency | ML-3: referee styles (clustering) |
| Burak | Q5: big-club treatment | ML-5: VAR before and after |

This is a team project. This repo is Daksh Raichura's copy for submission; the original team repo is at https://github.com/DevanshVajpayee/qst843-fairgame-submission

## Key findings

- Away teams get about 15% more cards than home teams, in all 14 leagues.
- - Without fans (COVID seasons) the away-card gap largely disappears.
  - - Much richer clubs get fewer cards for the same foul and more penalties.
    - - No clear sign that VAR closed these gaps.
      - - Close matches get about a minute more added time, but there is no reliable sign that referees favour a trailing home team.
        - - Referee strictness varies more than chance in every league.
         
          - ## Files
         
          - - FairGame Measuring referee decisions in European football.pdf: final presentation
            - - QST1-FairGame-Measuring-Referee-Decisions-in-Football.ipynb: analysis notebook (stage 1 and stage 2)
             
              - ## AI use
             
              - The team's AI-use disclosure is in the notebook's final section.
              - 
