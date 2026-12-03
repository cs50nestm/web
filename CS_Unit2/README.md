# Unit 2 Notes

## Strings and Arrays: code-a-longs

## Integer Arrays

### hours.c

The main function is given as starter code. The function you complete is `calculate_hours` which I've given you here.

```c
// TODO: complete the calc_hours function
float calc_hours(int hours[], int weeks, char output)
{
    int sum = 0;
    for (int i = 0; i < weeks; i++)
    {
        // add hours[i] to sum
        sum = sum + hours[i];
    }
    if (output == 'T')
    {
        return sum;
    }
    else
    {
        return (float) sum / weeks;
    }
}
```

## Strings

### print.c
```c
#include <cs50.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    // Get User Input
    string text = get_string("Text: ");

    // Print character by character reverse order
    for (int i = 0, len = strlen(text); i < len; i++)
    {
        printf("%i\n", text[i]);
    }
}
```


### alphabetical.c
```c
#include <cs50.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    // User Input
    string text = get_string("Text: ");

    // Iterate through string
    for (int i = 1, len = strlen(text); i < len; i++)
    {
        // Check if two consecutive chars out of order
        if (text[i - 1] > text[i])
        {
            // Short circuit the loop
            printf("Not in alpha order!\n");
            return 0;
        }
    }

    // We didn't return above so chars in order
    printf("In alpha order!\n");
}

```

### initials.c
```c
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    string name = get_string("Name: ");

    printf("Initials: ");
    printf("%c", toupper(name[0]));

    for (int i = 1; i < strlen(name); i++)
    {
        if (name[i] == ' ')
        {
            // print next initial
            printf("%c", toupper(name[i + 1]));
        }
    }
    // print new line
    printf("\n");
}

```



### palindrome.c
```c
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    string s = get_string("Text: ");
    int len = strlen(s);
    bool palindrome = true;

    // Check chars from start and end
    for (int i = 0; i < len / 2; i++)
    {
        if (tolower(s[i]) != tolower(s[len - i - 1]))
        {
            palindrome = false;
            break;
        }
    }
    if (palindrome)
    {
        printf("PALINDROME\n");
    }
    else
    {
        printf("Not a palindrome.\n");
    }
}

```

### password.c
```c
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>
#include <string.h>

int POINTS[] = {1, 3, 3, 2, 1, 4, 2, 4, 1, 8, 5, 1, 3, 1, 1, 3, 10, 1, 1, 1, 1, 4, 4, 8, 4, 10};

int calculate_score(string word);

int main(void)
{
    string word1 = get_string("Player 1: ");
    string word2 = get_string("Player 2: ");

    int score1 = calculate_score(word1);
    int score2 = calculate_score(word2);

    if (score1 > score2)
    {
        printf("Player 1 wins!\n");
    }
    else if (score2 > score1)
    {
        printf("Player 2 wins!\n");
    }
    else
    {
        printf("Tie!\n");
    }

}

int calculate_score(string word)
{
    int score = 0;
    for (int i = 0; i < strlen(word); i++)
    {
        if (isupper(word[i]))
        {
            int index = word[i] - 'A';
            int points = POINTS[index];
            score = score + points;
        }
        else if(islower(word[i]))
        {
            int index = word[i] - 'a';
            int points = POINTS[index];
            score = score + points;
        }
    }
    return score;
}
```

<!--
### initials.c

```c
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>
#include <string.h>

int main(void)
{
    string name = get_string("Name: ");

    for (int i = 0, length = strlen(name); i < length; i++)
    {
        if (isupper(name[i]))
        {
            printf("%c", name[i]);
        }
    }
    printf("\n");
}

```

### initials2.c (Using Command Line)

```c
#include <cs50.h>
#include <ctype.h>
#include <stdio.h>

int main(int argc, string argv[])
{
    if (argc < 2)
    {
        printf("Usage: ./initials2 first last\n");
        return 1;
    }

    for (int i = 1; i < argc; i++)
    {
        printf("%c", toupper(argv[i][0]));
    }
    printf("\n");
}

```



### anagram.c
```c
#include <cs50.h>
#include <stdio.h>
#include <ctype.h>
#include <string.h>

int main(void)
{
    // Get two strings to compare
    string s1 = get_string("Word 1: ");
    string s2 = get_string("Word 2: ");

    // Declare array to keep track of number of occurances of 
    // each letter where index for `a` is `0`, `b` is `1`, etc.
    int characters[26] = {0};

    // Iterate througn s1 to add up occurances of each letter
    for (int i = 0, len = strlen(s1); i < len; i++)
    {
        // Check if this char is an alpha letter
        if (isalpha(s1[i]))
        {
            // Calculate index that corresponds to this letter
            int index = tolower(s1[i]) - 'a';

            // Increment element which corresponds to this letter
            characters[index]++;
        }
        else
        {
            // Found a non-alpha char, so return
            printf("Alpha chars only!\n");
            return 1;
        }
    }

    for (int i = 0, len = strlen(s2); i < len; i++)
    {
        if (isalpha(s2[i]))
        {
            // Here we subtract one for each occurrance of a letter
            int index = tolower(s2[i]) - 'a';
            characters[index]--;
        }
        else
        {
            printf("Alpha chars only!\n");
            return 1;
        }
    }

    // If we have an anagram all values in characters array should be 0
    for (int i = 0; i < 26; i++)
    {
        if (characters[i] != 0)
        {
            // Non-zero element means letters in the two words don't match
            printf("Not an anagram!\n");
            return 0;
        }
    }

    // We didn't return above so we have an anagram
    printf("Anagram!\n");
}
```
-->
