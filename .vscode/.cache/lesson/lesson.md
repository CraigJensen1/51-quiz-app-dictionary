# Lesson: 51: Quiz App (Dictionary)

Cheat concern: medium

## Estimated time

~45 minutes

## Goal

Write a C# quiz program that keeps questions and answers in a dictionary and shows the score.

## Concepts

Dictionary<string, string>, foreach over pairs, Trim(), ToLower(), if / else, and counting a score.

## Instructions (step by step)

Lesson: Quiz App (Dictionary). The student writes a C# quiz program that keeps questions and answers in a dictionary and shows the score.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Questions. The student creates a dictionary with at least three questions as keys and their answers as values. Recap dictionaries from assignment 49.
3. Ask each one. A foreach loop shows the Key and reads an answer. A yellow warning about a possible null value after Console.ReadLine is fine for now.
4. Compare. Recap Trim() and ToLower() from assignment 10. Both sides are cleaned before comparing. The program says correct, or incorrect with the right answer.
5. Score. A counter starts at 0 before the loop. The last line shows the score and the number of questions, which comes from Count.
6. Test it. Have the student answer one with odd capitals and spaces, one wrong, and one right. Then add a question and check that the total changes by itself.
7. Explain it. Ask the student, in their own words, why both answers are cleaned, and where the number of questions comes from.

Common mistakes: cleaning only one side, comparing with the Key and not the Value, creating the score inside the loop, typing the number of questions as a fixed number, two questions that are the same text.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Write questions that have exactly one short answer, so that nobody loses a point because of the wording. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Store the questions**
   Student must show: A dictionary holds at least three questions with their answers.
3. **Ask every question**
   Student must show: A loop shows each question and reads an answer.
4. **Check the answers**
   Student must show: Both the typed and the right answer are cleaned with Trim and ToLower before comparing, and a wrong answer shows the right one.
5. **Show the score**
   Student must show: The last line shows how many were correct out of the number of questions, and the student tested right, wrong and oddly typed answers.
6. **Explain it**
   Student must show: The student explains in their own words why both answers are cleaned, and where the number of questions comes from.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 10

- After checkpoint 1: "Checkpoint 1 of 6 done · about 40 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 30 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 25 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 15 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 10 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Key and Value in a loop

```csharp
var menu = new Dictionary<string, string> { { "Soup", "tomato" }, { "Pie", "cherry" } };
foreach (var dish in menu)
    Console.WriteLine(dish.Key + " with " + dish.Value);
```

### Cleaning text before comparing

```csharp
string badge = "  Gate-7";
string door = "GATE-7 ";
Console.WriteLine(badge == door);
Console.WriteLine(badge.Trim().ToLower() == door.Trim().ToLower());
```

### How many pairs

```csharp
var codes = new Dictionary<string, int> { { "red", 1 }, { "blue", 2 } };
Console.WriteLine($"{codes.Count} colors");
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
