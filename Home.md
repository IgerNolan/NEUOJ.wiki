    #include <stdio.h>

    #define 编程 快乐

    int main() {

        int proficiency;

        printf("欢迎来到东大OJ维基!\nWelcome to the NEUOJ wiki!");

        printf("这篇文章旨在帮助各位苦于难以找到东大OJ中正确解题思路或参考答案的各位同志。");

        printf("请输入你对编程的熟练程度\n1. 新手 2. 说的过去 3. 熟练工 4. 大师");

        scanf("%d", &proficiency);

        if (proficiency <= 2) {

            printf("希望你能感受到编程的快乐。");

        } else {

            printf("欢迎发表你的经验与技巧。");

        }

        printf("各位可以发表自己对代码的看法。"); // 不懂就问

        /* 最后，祝各位能在这里有所收获！ */

        return 0;

    }
