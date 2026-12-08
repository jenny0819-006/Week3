# Assignment 2

## 1. Loaded Dice

### A. 

Each simulation is drawn twice from 1 to 6 medium probability, representing the points of two fair dice. It adds the two results and counts the ratio of 2 to 12 in total.replace=TRUE means that the dice can still get any face value after each simulation. `table()` Count each point and the number of occurrences, and then divide by the simulated number of times to get the ratio.
dice_distribution <- function(n) {
  die1 <- sample(1:6, size=n, replace=TRUE)
  die2 <- sample(1:6, size=n, replace=TRUE)
  dice_sum <- die1 + die2
  distribution <- table(dice_sum) / n}

### B. 

distribution <- dice_distribution(100000)
p_equal_7 <- sum(distribution[names(distribution) == "7"])
p_less_7 <- sum(distribution[as.numeric(names(distribution)) < 7])
p_greater_7 <- sum(distribution[as.numeric(names(distribution)) > 7])

p_equal_7=0.16986
p_less_7=0.41710
p_greater_7 =0.002094

### C. 
Assuming that each dice is independent of each other, the first three friends bet "less than 7" and win, and the last two times bet "exact exactly 7" and win. The probability of these five consecutive results is the probability of the first three "less than 7" multiplied by the probability of the next two "exactly 7".

p_streak <- p_less_7^3 * p_equal_7^2

The theoretical probability of fair dice is (15/36)^3 * (6/36)^2 = 0.002009, about 0.20%. Therefore, the chance of winning this period under the fair dice is relatively small.

## 2. Calculating final grades

grades <- read.csv("2214_Grades_sim.csv", header=TRUE)
practical_columns <- paste("Practical_", 1:11, sep="")
assignment_columns <- c("Assignment_1", "Assignment_2")
peer_columns <- c("PeerGrading_A1", "PeerGrading_A2")

### A. 

calculate_final_grade <- function(P, A, G, topic, presentation,
                                  report, final_presentation) {
  project_grade <- 0.05 * topic + 0.10 * presentation +
                   0.425 * report + 0.425 * final_presentation
  final_grade <- 0.40 * P + 0.15 * A + 0.15 * G +
                 0.30 * project_grade}

### B. 

grades$FinalGrade_loop <- 0

for (i in 1:nrow(grades)) {
  P <- rowMeans(grades[i, practical_columns])
  A <- rowMeans(grades[i, assignment_columns])
  G <- rowMeans(grades[i, peer_columns])

grades$FinalGrade_loop[i] <- calculate_final_grade(
    P,
    A,
    G,
    grades$Project_Topic[i],
    grades$Project_Proposal_Pres[i],
    grades$Project_Final_Report[i],
    grades$Project_Final_Pres[i])}

### C. 

loop_time <- system.time({
  grades$FinalGrade_loop <- 0

  for (i in 1:nrow(grades)) {
    P <- rowMeans(grades[i, practical_columns])
    A <- rowMeans(grades[i, assignment_columns])
    G <- rowMeans(grades[i, peer_columns])

    grades$FinalGrade_loop[i] <- calculate_final_grade(
      P,
      A,
      G,
      grades$Project_Topic[i],
      grades$Project_Proposal_Pres[i],
      grades$Project_Final_Report[i],
      grades$Project_Final_Pres[i])})

vector_time <- system.time({
  P <- rowMeans(grades[, practical_columns])
  A <- rowMeans(grades[, assignment_columns])
  G <- rowMeans(grades[, peer_columns])

  project_grade <- 0.05 * grades$Project_Topic +
                   0.10 * grades$Project_Proposal_Pres +
                   0.425 * grades$Project_Final_Report +
                   0.425 * grades$Project_Final_Pres

  grades$FinalGrade_vector <- 0.40 * P + 0.15 * A + 0.15 * G +
                              0.30 * project_grade})

### D. 

letter_grade <- function(final_grade) {
  if (final_grade >= 93) {return("A")} 
    else if (final_grade >= 90) {return("A-")}
    else if (final_grade >= 87) {return("B+")}
    else if (final_grade >= 83) {return("B")}
    else if (final_grade >= 80) {return("B-")}
    else if (final_grade >= 77) {return("C+")}
    else if (final_grade >= 73) {return("C")}
    else if (final_grade >= 70) {return("C-")}
    else if (final_grade >= 67) {return("D+")}
    else if (final_grade >= 63) {return("D")}
    else if (final_grade >= 60) {return("D-")}
    else {return("F")}}

grades$LetterGrade <- ""
for (i in 1:nrow(grades)) {grades$LetterGrade[i] <- letter_grade(grades$FinalGrade_vector[i]}

## 3.Parallelize that
I'm sorry that I'm not at school these days, and my attempt to install vpn failed, so I left this question blank.
