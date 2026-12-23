# Flashcard-app-c
A command-line flashcard app in C to create cards, save them to a file and test yourself with scoring
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_CARDS 100
#define LEN 200
#define FILENAME "cards.txt"

typedef struct {
    char question[LEN];
    char answer[LEN];
} Card;

/* Reads one line. Exits cleanly if input ends. */
static void read_line(char *buf, int size)
{
    if (!fgets(buf, size, stdin))
        exit(0);
    if (!strchr(buf, '\n')) {           /* line too long: drop the rest */
        int c;
        while ((c = getchar()) != '\n' && c != EOF)
            ;
    }
    buf[strcspn(buf, "\n")] = '\0';
}

/* File format: one card per line, question<TAB>answer */
static int load_cards(Card cards[])
{
    FILE *f = fopen(FILENAME, "r");
    char line[2 * LEN + 2];
    int n = 0;

    if (!f)
        return 0;
    while (n < MAX_CARDS && fgets(line, sizeof line, f)) {
        line[strcspn(line, "\n")] = '\0';
        char *tab = strchr(line, '\t');
        if (!tab)
            continue;
        *tab = '\0';
        snprintf(cards[n].question, LEN, "%.*s", LEN - 1, line);
        snprintf(cards[n].answer, LEN, "%.*s", LEN - 1, tab + 1);
        n++;
    }
    fclose(f);
    return n;
}

static void add_card(Card cards[], int *n)
{
    if (*n >= MAX_CARDS) {
        puts("Deck is full.");
        return;
    }
    Card *c = &cards[*n];

    printf("Question: ");
    read_line(c->question, LEN);
    printf("Answer: ");
    read_line(c->answer, LEN);

    /* tabs separate fields in the file, so replace any typed ones */
    for (char *p = c->question; *p; p++) if (*p == '\t') *p = ' ';
    for (char *p = c->answer; *p; p++) if (*p == '\t') *p = ' ';

    if (!c->question[0] || !c->answer[0]) {
        puts("Question and answer cannot be empty.");
        return;
    }
    FILE *f = fopen(FILENAME, "a");
    if (!f) {
        perror("Could not save");
        return;
    }
    fprintf(f, "%s\t%s\n", c->question, c->answer);
    fclose(f);
    (*n)++;
    puts("Card saved.");
}

static void study(const Card cards[], int n)
{
    char input[16];
    int correct = 0;

    if (n == 0) {
        puts("No cards yet. Add some first.");
        return;
    }
    for (int i = 0; i < n; i++) {
        printf("\nCard %d/%d: %s\n", i + 1, n, cards[i].question);
        printf("Press Enter to see the answer...");
        read_line(input, sizeof input);
        printf("Answer: %s\n", cards[i].answer);
        printf("Did you get it right? (y/n): ");
        read_line(input, sizeof input);
        if (input[0] == 'y' || input[0] == 'Y')
            correct++;
    }
    printf("\nScore: %d/%d\n", correct, n);
}

int main(void)
{
    static Card cards[MAX_CARDS];
    int n = load_cards(cards);
    char choice[16];

    for (;;) {
        printf("\n1. Add card\n2. Study\n3. Quit\nChoice: ");
        read_line(choice, sizeof choice);
        switch (choice[0]) {
        case '1': add_card(cards, &n); break;
        case '2': study(cards, n); break;
        case '3': return 0;
        default:  puts("Enter 1, 2 or 3.");
        }
    }
}
