# Demon-Slayer-Battles
Pick a Demon Slayer, choose your demon, and fight — a C battle simulator with 14 slayers, 14 demons, and randomised combat.
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <time.h>

//Slayers
struct Slayer {
    char name[50];
    char weapon[50];
    char personality[200];
    int hp;
    int attack;
};

//Demons
struct Demon {
    char name[50];
    char ability[50];
    char personality[200];
    int hp;
    int attack;
};

//Slayers list
struct Slayer slayers[] = {
    {"Tanjiro kamado", "Black nirchin blade", "Kind and determined.", 120, 25},
    {"Zenitsu Agatsuma", "Thunder Blade", "Cowardly but fast.", 110, 30},
    {"Inosuke Hashibira", "Dual blades", "Wild and aggressive.", 130, 27},
    {"Giyu Tomioka", "Water Blade", "Calm and silent", 125, 26},
    {"Shinobu Kocho", "Poison Blade", "gentle but deadly.", 100, 28},
    {"Rengoku Kyojuro", "Flame Blade", "Passionate but Loud.", 140, 29},
    {"Tengen Uzui", "Dual Nirchin Cleavers", "Flashy and Dramatic", 135, 30},
    {"Mitsuri kanroji", "Whip Blade", "Kind and Emotional.", 115, 27},
    {"Muichiro Tokito", "Mist Blade", "Quiet prodigy", 105, 30},
    {"Sanemi Shinazugawa", "Wind Blade", "Aggressive", 135, 28},
    {"Gyomei Hijema", "Flail and Axe", "Strong and emotional", 150, 26},
    {"Kanao Tsuyuri", "Flower Sword", "Precise and Quiet", 110, 25},
    {"Aoi Kanzaki", "Medical Support", "Strict but caring", 90, 15},
    {"Tsukikage Ren", "Moonshade Blade", "Silent and Deceptive", 125, 31}
};

//Demons List
struct Demon demons[] = {
    {"Kokushibo", "Moon Breathing", "Overwhelming power", 150, 30},
    {"Douma", "Ice manipulation", "Disturbing Enthusiasm", 135, 28},
    {"Akaza", "Destructive Death", "Honours Strenght", 140, 29},
    {"Hantengu", "Emotion Clones", "Splits into emotions", 130, 27},
    {"Gyokko", "Vase Teleport", "Twisted artist", 120, 26},
    {"Gyutaro", "Blood Stickles", "cruel", 135, 28},
    {"Raika", "Lightning Decay", "Fast and destructive", 125, 29},
    {"Shizume", "Dream mist", "Hypnotic", 120, 27},
    {"Kurobane", "Shadow Control", "Silent killer", 130, 28},
    {"Enmu", "Dream Control", "Mind Manipulator", 115, 26},
    {"Zetsuen", "Absolute frost", "Cold Strategist", 140, 27},
    {"Akari", "Moon Blood Art", "Twisted Power", 135, 30},
    {"Jigoku", "hellfire chains", "Sadistic", 145, 29},
    {"Raidenmaru", "Thunder Explosions", "Loud, chaotic, destructive", 140, 29},
};

int slayerCount = sizeof(slayers) / sizeof(slayers[0]);
int demonCount = sizeof(demons) / sizeof(demons[0]);

//Show Slayers
void showSlayers() {
    printf("\n===== DEMON SLAYERS =====\n");
    for (int i = 0; i < slayerCount; i++) {
        printf("\n[%d] %s\n", i + 1, slayers[i].name );
        printf("Weapon: %s\n", slayers[i].weapon);
        printf("HP: %d | ATK/: %d\n", slayers[i].hp, slayers[i].attack);
    }
}

//Show Demons
void showDemons() {
    printf("\n===== UPPER MOONS =====\n");
    for (int i = 0; i < demonCount; i++) {
        printf("\n[%d] %s\n", i + 1, demons[i].name );
        printf("Ability: %s\n", demons[i].ability);
        printf("HP: %d | ATK/: %d\n", demons[i].hp, demons[i].attack);
    }
}

//Safe Input
int getChoice(int max) {
    int choice;
    scanf("%d", &choice);

    while (choice < 1 || choice > max) {
        printf("Invalid. Try Again: ");
        scanf("%d", &choice);
    }
    return choice;
}

//Battle System
void battle(struct Slayer s, struct Demon d) {
    printf("\n--- %s VS %s ---\n\n", s.name, d.name);

    while (s.hp > 0 && d.hp > 0) {
        int sDamage = s.attack + (rand() % 10);
        int dDamage = d.attack + (rand() % 10);

        printf("%s attacks with %s!\n", s.name, s.weapon);
        printf("Deals %d damage!\n", sDamage);
        d.hp -= sDamage;

        if (d.hp <= 0) break;
        printf("%s counters using %s!\n", d.name, d.ability);
        printf("Deals %d damage!\n", dDamage);
        s.hp -= dDamage;

        printf("\n %s HP: %d | %s HP: %d\n\n", s.name, s.hp, d.name, d.hp);
    }
    if (s.hp > 0)
    printf("*** %s WINS!\n", s.name);
    else
    printf("*** %s WINS!\n", d.name);
}

//Main
int main() {
    srand(time(0));

    char FIGHT [20];
    printf("Type 'FIGHT' to begin: ");
    scanf("%s", FIGHT);

    if (strcmp(FIGHT, "FIGHT") == 0) {
        showSlayers();
        printf("\nChoose your Slayer (enter the number): ");
        int s = getChoice(slayerCount);

        showDemons();
        printf("\nChoose your Demon (enter the number): ");
        int d = getChoice(demonCount);

        battle(slayers[s - 1], demons[d - 1]);
    }else {
        printf("Wrong input.\n");
    }
    return 0;
}
