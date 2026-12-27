#include <stdio.h>
#include <string.h>

struct Date {
    int day, month, year;
};

struct Member {
    int id;
    char name[50];
    char plan[20];
    struct Date start, expiry;
};

void addMember(struct Member *m, int *n) {
    FILE *fp = fopen("gym.txt", "a");

    printf("Enter Member ID: ");
    scanf("%d", &m[*n].id);

    printf("Enter Name: ");
    scanf(" %[^\n]", m[*n].name);

    printf("Enter Plan Type: ");
    scanf("%s", m[*n].plan);

    printf("Enter Start Date (DD MM YYYY): ");
    scanf("%d%d%d", &m[*n].start.day,
          &m[*n].start.month, &m[*n].start.year);

    printf("Enter Expiry Date (DD MM YYYY): ");
    scanf("%d%d%d", &m[*n].expiry.day,
          &m[*n].expiry.month, &m[*n].expiry.year);

    if (fp != NULL) {
        fprintf(fp, "%d %s %s %d %d %d %d %d %d\n",
                m[*n].id, m[*n].name, m[*n].plan,
                m[*n].start.day, m[*n].start.month,
                m[*n].start.year, m[*n].expiry.day,
                m[*n].expiry.month, m[*n].expiry.year);
        fclose(fp);
    }

    (*n)++;
    printf("Member added successfully!\n");
}

void renewMember(struct Member *m, int n) {
    int id, i, days;

    printf("Enter Member ID to renew: ");
    scanf("%d", &id);

    for (i = 0; i < n; i++) {
        if (m[i].id == id) {
            printf("Enter new expiry date (DD MM YYYY): ");
            scanf("%d%d%d", &m[i].expiry.day,
                  &m[i].expiry.month, &m[i].expiry.year);
            printf("Subscription renewed successfully!\n");
            return;
        }
    }

    printf("Member not found!\n");
}

void listMembers(struct Member *m, int n) {
    int i;
    struct Date today;

    printf("Enter Today's Date (DD MM YYYY): ");
    scanf("%d%d%d", &today.day, &today.month, &today.year);

    printf("\nActive Members:\n");

    for (i = 0; i < n; i++) {
        if (m[i].expiry.year > today.year ||
           (m[i].expiry.year == today.year &&
            m[i].expiry.month > today.month) ||
           (m[i].expiry.year == today.year &&
            m[i].expiry.month == today.month &&
            m[i].expiry.day >= today.day)) {
            printf("%d %s %s\n", m[i].id, m[i].name, m[i].plan);
        }
    }

    printf("\nExpired Members:\n");

    for (i = 0; i < n; i++) {
        if (m[i].expiry.year < today.year ||
           (m[i].expiry.year == today.year &&
            m[i].expiry.month < today.month) ||
           (m[i].expiry.year == today.year &&
            m[i].expiry.month == today.month &&
            m[i].expiry.day < today.day)) {
            printf("%d %s %s\n", m[i].id, m[i].name, m[i].plan);
        }
    }
}

int main() {
    struct Member m[100];
    int n = 0, choice;

    do {
        printf("\n1. Add Member");
        printf("\n2. Renew Subscription");
        printf("\n3. List Active and Expired Members");
        printf("\n4. Exit");
        printf("\nEnter your choice: ");
        scanf("%d", &choice);

        switch (choice) {
            case 1:
                if (n < 100)
                    addMember(m, &n);
                else
                    printf("Member limit reached!\n");
                break;

            case 2:
                renewMember(m, n);
                break;

            case 3:
                listMembers(m, n);
                break;

            case 4:
                printf("Exiting program...\n");
                break;

            default:
                printf("Invalid choice!\n");
        }
    } while (choice != 4);

    return 0;
}
