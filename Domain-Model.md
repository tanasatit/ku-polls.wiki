# Iteration 1 Domain Model
<img width="818" alt="image" src="https://github.com/user-attachments/assets/3db8796c-e0eb-49ec-896a-8f828f27c337">

### Question class
- Represent Question(Poll). It contain question_text that represent question of Poll and contain other information 
### Choice class
- Represent each Choice for each Question
### Vote
- Represent Vote that each user cast. Users will vote on the Choice they prefer and model will create Vote objects that link User with Choice.

# Iteration 3 Domain Model
<img width="889" alt="image" src="https://github.com/user-attachments/assets/70c6e981-1e97-49ba-a911-2e72457e1fa5">
To count the number of votes for a specific choice, you can utilize the relationship between the Vote and Choice entities. In Django, this can be done efficiently by using the filter method on a QuerySet, followed by the count method to return the total number of votes for a given choice.

``` python
def votes(choice: Choice) -> int:
    """Return the total number of votes for a choice."""
    return Vote.objects.filter(choice=choice).count()
```