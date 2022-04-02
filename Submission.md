_In a nut shell..._

1. Fork this repository.
2. Open a _pull request_ from your fork to the _submission_ branch.
3. As you complete tasks, _commit_ your results.

You will need to make _some_ change before you will be able to open the pull
request. Add a `CONTRIBUTORS` file with all the members of the team and commit
that file to the repository.

Every commit that is pushed to your branch will automatically be reflected in
the pull request, so think of it like a _draft_.

**Note: No commits received _after_ the deadline will be accepted.**

<br>

Using Github
------------

Version control software, such as _Git_, has become an integral part of modern
data science practice. It allows for multi-person teams to work on the same code
and documentation on different computers at the same time. If you are unfamiliar
with how to use _Git_ and _Github_, a brief introduction at the beginning of the
competition should be sufficient, as well as whatever help is necessary during
the day.

A single person (doesn't matter who) should fork this repository and open the
_pull request_. Then, add the other members of the team as _Collaborators_
(under settings). This way, they can _push_ changes to the same repository.

The `git` command is available on the [Halstead](https://www.rcac.purdue.edu/compute/halstead)
cluster and it is recommended that you login there to create your "local" clone.

<br>

Materials
---------

There are three folders in the repository that have been pre-created for you.

```
AITP2022-DS-Challenge/
├── README.md
├── code/
├── docs/
└── outputs/

3 directories, 1 file
```

At the end of the day, you will be tasked with presenting the work that you've done to
the judging personnel. Further, all of the materials you have produced will be used for
assessing your work. The three folders provided give a consistent, and largely self
explanatory, framework for organizing your submission.

Any _code_ that is used should be organized within that folder. The outputs generated
by that code should be organized below that folder.

**Note: Do not commit large data files to Git, those should stay in your _Scratch_ space
on the cluster. See [Resources](Resources).**

You should develop the story telling aspect of your work in markdown files within the
_docs_ folder. It is expected that you will make use of these during your presentation.
**Nobody should be making any slide presentations!** The advantage of markdown is its
simplicity (you don't have time to be polishing a slide deck!) and they can be rendered
nicely on the web by Github. This helps the judging personnel review your work without
having to download or run any software.

Within the _docs_ folder, feel free to organize your markdown pages by the _Stages_
outlined on the [Challenge](Challenge) wiki page. If you pursue multiple lines of
inquiry, isolate those as subfolders within the _docs_ folder.

Example:

```
AITP2022-DS-Challenge/
├── README.md
├── code/...
├── docs/
    ├── 01_data.md
    ├── 02_validation.md
    ├── 03_analysis.md
    ├── 04_visuals.md
    └── 05_insights.md
└── outputs/...
```

**Note: If you use Jupyter notebooks to do your work, these can be rendered by
Github and it is acceptible to organize your submission entirely within the
`code` folder (with code and outputs inlined with your prose in the
notebook).**

<br>

Workflow
--------

More details on using the cluster are provided in the [Resources](Resources)
section of the wiki. Here, we'll just outline the basic procedure for working
through this challenge with Git+GitHub.

1. Clone your (or your partner's) fork of the repository locally.

    ```
    trainXX@halstead-a123:~ $ cd /scratch/halstead/t/trainXX
    trainXX@halstead-a123:~ $ git clone git+github.com:<USER>/AITP2022-DS-Challenge
    trainXX@halstead-a123:~ $ cd AITP2022-DS-Challenge
    ```

2. Do some work in the repository and then commit your changes.

    ```
    trainXX@halstead-a123:... $ git add --all
    trainXX@halstead-a123:... $ git commit -m '<some description>'
    ```

3. Regularly push changes up to github, fetching updates from your partner first.

    ```
    trainXX@halstead-a123:... $ git pull origin master --rebase
    trainXX@halstead-a123:... $ git push origin master
    ```

<br>

---

Previous: **[Challenge](Challenge)** &nbsp; | &nbsp;
Next: **[Scoring](Scoring)**
