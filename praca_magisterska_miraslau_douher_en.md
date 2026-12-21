# LLM-Mutants: An Analysis of the Effectiveness of Generating Mutation Operators Using Large Language Models

---

## Table of Contents

- [LLM-Mutants: An Analysis of the Effectiveness of Generating Mutation Operators Using Large Language Models](#llm-mutants-an-analysis-of-the-effectiveness-of-generating-mutation-operators-using-large-language-models)
  - [Table of Contents](#table-of-contents)
  - [Abstract](#abstract)
  - [Chapter Introduction](#chapter-introduction)
    - [Topic and Objective of the Thesis](#topic-and-objective-of-the-thesis)
    - [Structure of the Thesis](#structure-of-the-thesis)
  - [Mutation Testing](#mutation-testing)
    - [What is a Mutant?](#what-is-a-mutant)
    - [Killing a Mutant and the Mutation Score](#killing-a-mutant-and-the-mutation-score)
    - [The Mutation Testing Process Step by Step](#the-mutation-testing-process-step-by-step)
    - [Costs and Practical Problems](#costs-and-practical-problems)
  - [Mutation Operators in Classical Tools](#mutation-operators-in-classical-tools)
    - [What is PIT](#what-is-pit)
    - [Catalog of Classical Operators](#catalog-of-classical-operators)
      - [Design Mutants](#design-mutants)
      - [Integration Mutants](#integration-mutants)
      - [Object-Oriented Mutants](#object-oriented-mutants)
      - [Mutants Performed on the Grammar](#mutants-performed-on-the-grammar)
    - [Limitations of Classical Operators](#limitations-of-classical-operators)
  - [LLMs in Mutation Testing](#llms-in-mutation-testing)
    - [What are LLMs?](#what-are-llms)
    - [Applications of LLMs as Mutant Generators](#applications-of-llms-as-mutant-generators)
    - [Advantages and Limitations of LLMs in Mutation Testing](#advantages-and-limitations-of-llms-in-mutation-testing)
  - [Experimental Data and Metrics](#experimental-data-and-metrics)
    - [Dataset of Real Bugs](#dataset-of-real-bugs)
    - [Types of Mutants](#types-of-mutants)
      - [Compilable mutants](#compilable-mutants)
      - [Duplicate mutants](#duplicate-mutants)
      - [Equivalent mutants](#equivalent-mutants)
    - [Metrics and Evaluation Criteria](#metrics-and-evaluation-criteria)
      - [LLM New Mutant Rate](#llm-new-mutant-rate)
      - [Real Bug Detection Rate](#real-bug-detection-rate)
      - [Average Ochiai Rate](#average-ochiai-rate)
      - [High Average Ochiai Rate](#high-average-ochiai-rate)
      - [High Ochiai Mutant Rate](#high-ochiai-mutant-rate)
      - [Coupling Rate](#coupling-rate)
      - [Average Mutant Generation Time](#average-mutant-generation-time)
      - [Cost per Useful Mutant](#cost-per-useful-mutant)
    - [Aim of the Thesis and Research Questions](#aim-of-the-thesis-and-research-questions)
  - [Experimental Assumptions and Methodology](#experimental-assumptions-and-methodology)
    - [Generation of Mutants](#generation-of-mutants)
    - [Course of the Experiment](#course-of-the-experiment)
  - [Analysis of Results and Conclusions](#analysis-of-results-and-conclusions)
    - [General Statistics of the Experiment](#general-statistics-of-the-experiment)
    - [RQ1 - Diversity and Novelty of LLM Mutants](#rq1---diversity-and-novelty-of-llm-mutants)
      - [Classification of New Mutants by PIT Families](#classification-of-new-mutants-by-pit-families)
      - [Mutation Patterns Outside PIT](#mutation-patterns-outside-pit)
      - [Answer to RQ1](#answer-to-rq1)
    - [RQ2 - Similarity of Mutants to Real Defects](#rq2---similarity-of-mutants-to-real-defects)
      - [Results of the Similarity Metrics](#results-of-the-similarity-metrics)
      - [Answer to RQ2](#answer-to-rq2)
    - [RQ3 - Costs and Efficiency of the Approach](#rq3---costs-and-efficiency-of-the-approach)
      - [Generation Time and Cost per Individual Mutant](#generation-time-and-cost-per-individual-mutant)
      - [Answer to RQ3](#answer-to-rq3)
  - [Summary and Conclusions](#summary-and-conclusions)
  - [Bibliography](#bibliography)
  - [Repositories](#repositories)

## Abstract

Mutation testing consists of introducing small, deliberate changes into code in order to assess the quality of tests.
Classical tools, such as PIT, rely on a fixed set of deterministic rules for mutant generation.
This thesis analyzes the effectiveness of mutant generation by LLMs with respect to novelty, similarity to real bugs, and generation cost.
The experiment was carried out on 843 defects, generating more than 156,000 mutants using PIT and the gemma4 and qwen3.6 models.
The results show that LLMs can generate mutants that have no counterparts in PIT.
LLM mutants more often correspond to real bugs and achieve higher quality metrics, although their generation is slower.
LLMs are a valuable complement to classical tools, particularly in a hybrid approach that combines the speed of PIT with the greater realism of LLM mutants.

---

## Chapter Introduction

### Topic and Objective of the Thesis

The development of *large language models* (LLMs) and of tools based on this technology has led to the widespread use of automatic code generation in software production.
This approach makes it possible to speed up the work of software engineers.
However, it requires more thorough verification in order to reach a sufficiently high level of confidence in the correctness of the generated code, which remains a necessary condition for safe deployment.
One of the best methods for assessing the quality of tests is mutation testing, which consists of introducing small changes into the code and checking whether the existing tests are able to detect them.
However, classical mutation tools have only a small catalog of operators, which limits the space of defects that programmers actually make.

On the other hand, LLMs, which are trained on most of the code datasets and bug histories available on the internet, have broader knowledge of the defects introduced in production software.
This makes it possible to use LLMs to generate more unexpected and realistic mutants.
This allows one to go beyond the limited set of rules available in classical mutation tools and thereby improve test quality.
In turn, this can strengthen the level of confidence in software, including automatically generated code.

The aim of this thesis is to analyze the effectiveness of generating mutation operators using LLMs in comparison with classical operators.
Within the study, new LLM operators, their proximity to real bugs, and their efficiency in comparison with classical operators will be analyzed.

### Structure of the Thesis

The content of the chapters presented in the thesis is as follows:

- **Chapter 1** Topic and objective of the thesis, together with the content of the individual chapters.
- **Chapter 2** Definition of mutation testing, mutation score, types of mutants, and a description of the mutation testing process.
- **Chapter 3** Classical mutation operators on the example of the PIT tool, its operating principle, and the catalog of classical operators from the ALL group.
- **Chapter 4** Large language models in software engineering and mutation testing, the role of LLMs as generators of mutants and code changes, and the associated risks.
- **Chapter 5** Real bugs from the Defects4J 3.0.1 dataset, measures of similarity of mutants to defects determined on the basis of test profiles, and the definitions of all metrics and evaluation criteria used in the study.
- **Chapter 6** Experimental methodology: the course of the study, generation of mutants by LLMs and PIT, verification of results, and data collection for further analysis of metrics.
- **Chapter 7** Analysis of the experimental results, interpretation of the numerical data, answers to the research hypotheses, comparison of LLMs and PIT, and limitations of the study.
- **Summary** Main conclusions of the thesis.

## Mutation Testing

Mutation testing is a technique for assessing how well tests detect defects in code.
It consists of deliberately introducing small changes into the program code and then checking whether the tests are able to detect these changes.
Each such change creates a new version of the code, called a mutant, which is then checked by the tests.
This makes it possible to assess how well the tests verify the logic and requirements of the program and whether they are able to detect potential errors in the code.

Assessing the quality of automated tests is one of the most important problems in software engineering.
The most commonly used way of assessing it is to measure the so-called *code coverage*, that is, the percentage of code that is executed during tests.
However, the problem is that even if code is executed, this does not necessarily mean that it is checked.
A test that calls a method but does not check its result may have 100% code coverage, yet provide no information about whether the program works correctly and meets business requirements.
It is therefore important to check whether the tests are able to detect an error when one occurs.

The most important question that code coverage does not answer is: are the tests really able to detect an error if one occurs?
The answer to this question is provided by mutation testing.
Instead of checking what percentage of code is executed, mutation testing checks whether the tests are able to distinguish the correct behavior of the program from incorrect behavior.
This makes it possible to assess not only the correctness of a test, but also how well a given test case has been defined.
This is done by deliberately introducing small changes into the code and checking whether the tests detect these changes.
If a change is not detected, this means that the tests are not good enough.

Mutation testing is therefore a tool that helps assess how good our tests are, not merely how far they reach.
Its usefulness stems from the fact that it asks what would happen if an error occurred, rather than asking what has been executed.
To carry out such an assessment, one must first define what a mutant is and how its analysis proceeds.

### What is a Mutant?

A mutant is a special version of code that is created by introducing a small change into the original code.
This change is deliberate and results from a specific rule called a mutation operator.
The definition of a mutant is relatively simple, but it contains several important details.
- First, a mutant differs from the original in only one place.
- Second, the change is deliberate, not random. In the classical approach, it is a specific mutation operator.
- Third, a mutant is not an error that occurs in a production system, but rather an artificial simulation of errors that may occur in code.
For this reason, the simulation should be as similar as possible to real errors, so that the use of mutation testing to assess the quality of unit tests is effective.

The purpose of a mutant is to check whether existing tests are able to detect errors.
Typical changes introduced by mutation operators include, for example, replacing the operator `<` with `<=`, negating a logical condition, and removing or replacing a method call.
Each of these changes simulates a different kind of error and may reveal a weakness in the test suite.
Verifying a mutant consists of running the complete set of unit tests on the mutated version of the program.
If at least one test fails, the mutant is "killed".
If all tests pass, the mutant "survives".
The survival of a mutant means that the tests are not sufficiently precise at the given place in the program, or even that they are incorrect.
This is often a signal that the tests do not check the appropriate requirements of the code.
The result of verifying a mutant says nothing about whether the code is correct, but it shows how carefully the tests observe it.
To assess the quality of tests, the mutation score metric is used, which describes how to measure the overall verification result for the whole set of mutants.

### Killing a Mutant and the Mutation Score

Once the mutants have been generated, they are assessed by running the unit test suite on the modified code.
At this stage, it is checked whether the existing unit tests are able to identify that a defect changing the behavior of the program has been introduced into the code.
This may mean that the mutant contains both a significant change and an almost invisible fault in the code.
Regardless of the nature of the change, if at least one test fails, this means that the mutant has been "killed" (killed mutant).
This indicates that the tests react correctly to modifications in the behavior of the program that could potentially be an error in the code.

In the other case, when the unit tests did not detect changes in the code, the mutant is classified as "surviving" (survived mutant).
This means that the tests insufficiently cover the code, do not check the appropriate requirements, or contain errors.
In every such case, failing to detect a mutant indicates a weakness of the tests, which makes it possible to estimate the quality of the test suite and to infer the quality of the code checked by these tests.

To numerically assess the effectiveness of a test suite in the context of mutation testing, the mutation score metric is used.
This metric makes it possible to determine what percentage of the mutants that were successfully compiled was killed by the unit test suite.

```
mutation score = number of killed mutants / number of compiled mutants
```

For clarity, consider an example. If 100 mutants were generated during testing.
Of these, 20 did not compile and were excluded from the set of mutants.
The tests were executed on the remaining 80 mutants, of which 60 were killed and 20 survived.
In this case, the mutation score = 60 / 80 = 75%.
This result means that the test suite detects 75% of the simulated faults.
In general, a higher mutation score suggests better effectiveness of the tests in detecting potential bugs.
Conversely, a lower value suggests that the tests may require improvement, because they do not detect simulated faults in the code.

However, it must be remembered that the mutation score is not an unambiguous measure of the quality of unit tests.
This metric should be interpreted solely in the context of the generated mutants, on which the results of mutation testing depend entirely.
For example, a large number of similar or very trivial mutants may lead to erroneous conclusions.
Mutation testing must be approached with caution in order to interpret the results correctly.

### The Mutation Testing Process Step by Step

The mutation testing process was first described in 1978 by DeMillo [5].
In practice, the whole process consists of successive stages, in which each subsequent step depends on the outcome of the preceding stage [2],[4].
At the beginning, a so-called set of mutants is generated, after which it is checked whether they are technically correct, so that tests can be run on them.
Next, the results are analyzed and the data are interpreted, using measures such as the "mutation score" and other established metrics, in order to assess the quality of the tests.

![Mutation Testing Process](images_en/proces-testowania-mutacyjnego.png)

1. At the beginning, a fragment of code to be analyzed is selected. 
2. A set of mutants is generated in order to simulate potential faults in the code.
3. For each generated mutant, technical correctness is checked, most often by compilation, so that only mutants that can be executed proceed to the next stage.
4. For the mutants that passed this stage, the test suite is executed in order to check whether the introduced change causes an observable change in the behavior of the code.
5. After the tests are completed, a mutant is classified as killed if at least one test fails, or as surviving if the entire test suite passes.
6. The next step is to calculate the mutation score, that is, the percentage of killed mutants among those that passed the technical verification stage.
7. Finally, the results are interpreted in order to assess the quality of the tests, which require improvement or supplementation.

### Costs and Practical Problems

The greatest obstacle to applying mutation testing in practice is the high computational and time cost associated with generating, compiling, and running a large number of mutants.
Each mutant requires separate verification, so the total cost of the analysis grows very quickly.
If a project contains N tests and M mutants have been generated for it, the number of executions grows approximately in proportion to the product of N and M, which introduces a significant infrastructural and time overhead.
For this reason, although mutation testing provides very valuable information about test quality, it is rarely applied in production projects or is restricted only to the most critical modules.

One of the basic ways to reduce this cost is to reduce the number of mutants analyzed.
The literature [4] describes mutant sampling (random selection of a representative subset of mutants) and selective mutation (restricting the analysis to the operators regarded as the most informative).
Such an approach makes it possible to shorten execution time while keeping the mutation score estimate very close to the original mutation score.
In addition, modern tools seek to speed up the analysis through parallelism, limiting the number of tests executed, and mutation at the JVM bytecode level, which is used, among others, by PIT [1],[2].

Generating mutants using LLMs may also be a partial way of mitigating this problem.
In contrast to classical mutation operators, which are based on a broad catalog of operators, LLMs can potentially generate a smaller number of mutants that are closer to real bugs in the code.
In such a case, reducing the number of candidates may lower the cost of subsequent compilation and test execution.
An additional advantage is that small, quantized LLMs that achieve good results on benchmarks already exist, for which the computational cost and the time of a single generation may be relatively low.
This means that, with an appropriately chosen model and mutant selection strategy, the LLM-based approach may partially improve the practical cost-effectiveness of mutation testing, increasing the accessibility of this approach to a wider range of production projects.

---

## Mutation Operators in Classical Tools

The main purpose of mutation operators is to simulate typical faults in code.
Classical mutation operators are a set of defined code transformation rules whose purpose is to create artificial faults of a predictable nature.
Their greatest advantage is repeatability, since each operator describes a clearly defined pattern of change, which allows relatively easy automation and full control over the process of generating mutants.
In this chapter, the classical operators implemented by the PIT tool [1] are presented as a widely used and well-documented solution.

### What is PIT

PIT is a mutation testing tool for projects written in Java.
In this thesis, it constitutes a representative source of classical mutation operators, since it provides both public documentation with operator definitions and open source code.
This makes it possible to unambiguously determine which mutants are generated, which will be needed in the further analysis.
The study included the stable operators available in the PIT documentation, excluding experimental operators, which for the most part repeat the stable operators.

### Catalog of Classical Operators

In classifying mutation operators, the classification presented by Ammann and Offutt [4] was used.
On this basis, the PIT operators from the "ALL" group were arranged into four families, in order to define an ordered list of classical mutants for comparison with the mutants generated by LLMs.

#### Design Mutants

Design mutants constitute a set of modifications of the source code that simulate simple local faults in logic.
They cover arithmetic operations, increments, relational operators, bitwise operators, and literals occurring within a single method.

- `Conditionals Boundary` - is used to test the correctness of boundary conditions. It works by replacing `<` with `<=`, `<=` with `<`, `>` with `>=`, and `>=` with `>`.
- `Increments` - checks the correctness of updates to local variables. It works by replacing increments with decrements and vice versa.
- `Invert Negatives` - examines the correctness of the use of the sign of numerical values. It works by removing negation or inverting the sign of a variable, but does not mutate negative literals.
- `Math` - is responsible for mutations of arithmetic, bitwise, and shift operators. It covers, among others, the replacements of `+` with `-`, `*` with `/`, `%` with `*`, `&` with `|`, and `<<` with `>>`.
- `Negate Conditionals` - is used to check the logic of comparisons. It works by replacing `==` with `!=`, `!=` with `==`, `<` with `>=`, `<=` with `>`, and `>` with `<=`.
- `Inline Constant` - mutates literals assigned to non-final variables. Depending on the type, it changes them to boundary values or increases their value.
- `Remove Increments` - removes the increment of local variables.

Design mutants are the most numerous in the PIT catalog.
This follows from the fact that classical mutation testing has historically focused on minor faults within a single unit of code, such as an incorrect comparison boundary or an improper modification of a local variable.

#### Integration Mutants

Integration mutants constitute a set of modifications of the source code that examine the correctness of the cooperation between methods and of the flow of values between code components.

- `Void Method Call` - removes calls to methods of type `void`. This makes it possible to check whether the tests detect the absence of the side effect of an operation that returns nothing.
- `Non Void Method Calls` - removes calls to methods that return a value and replaces their result with the default Java value for the given type, for example `0`, `false`, `0.0`, or `null`.
- `Argument Propagation` - replaces an entire method call with one of its arguments of a compatible type. It examines the omission of the method's logic and the subsequent use of the input value.

If removing a method call or replacing the passed parameters does not affect the test results, this may indicate that the integration between elements of the program is not sufficiently well tested.

#### Object-Oriented Mutants

Object-oriented mutants constitute a set of modifications of the source code that simulate faults related to the use of object-oriented mechanisms.

- `Constructor Calls` - replaces a constructor call with the value `null`. It is used to examine the robustness of the program against the absence of a properly initialized object.
- `Big Integer` - replaces method calls on `BigInteger` objects. It represents faults in the use of the object-oriented numerical API.
- `Big Decimal` - replaces method calls on `BigDecimal` objects. It represents faults in the use of the object-oriented numerical API for decimal numbers.
- `Member Variable` - removes assignments to object fields, including final fields, so that the fields take the default Java values.
- `Naked Receiver` - replaces a method call with the receiver of the call itself, which means omitting the logic of that method while preserving the object.

Although PIT does not implement the entire catalog of classical object-oriented operators known from the literature, it contains a sufficiently representative group related to object-oriented programming.

#### Mutants Performed on the Grammar

Mutants performed on the grammar comprise modifications that simulate faults in control flow or in returning a result from a method.
Unlike design mutants, they do not concern only a single operator, but affect the semantics of the `return`, `if`, or `switch` statements.

- `Empty Returns` - replaces the result of a method with the empty representation corresponding to it. In practice, this may be an empty string, an empty collection, `Optional.empty()`, or a zero value. This operator makes it possible to check whether the tests distinguish an actual result from a result that is syntactically correct but semantically empty.
- `False Returns` - forces the return of `false` for boolean values. It is useful where the correctness of the program depends on individual logical decisions returned by the method.
- `True Returns` - forces the return of `true` for boolean values. It is analogous to `False Returns`.
- `Null Returns` - replaces the returned object with the value `null`. This operator makes it possible to check whether the tests correctly verify the absence of an expected object.
- `Primitive Returns` - replaces primitive values returned by a method with `0`. In this way, it examines whether the tests distinguish the result of a computation from the default value for a numeric type.
- `Remove Conditional` - removes the meaning of the condition and forces the execution or the skipping of an `if` or `else` branch. The PIT documentation distinguishes here specializations for equality and ordering conditions, as well as for the branch that is to be forced. This mutator checks whether the tests are sensitive to the choice of the execution path of the program itself.
- `Switch` - mutates the `switch` statement by replacing the default label with the first explicit label, and the remaining labels with the `default` value.
- `Remove Switch` - removes selected `case` labels in a `switch`, replacing them with the default branch.

A common feature of these mutants is that the mutations cover syntactic constructs responsible for selecting the execution path or for returning values from a method.
This makes it possible to examine whether the tests detect faults related not only to a local operator, but also to an incorrect control structure.

### Limitations of Classical Operators

Although PIT has a rich catalog, it is still a tool based on a finite set of manually defined rules designed by the authors of the tool.
Each operator describes only the kind of change that its creators anticipated.
Therefore, the space of possible defects is simulated by a relatively limited area of mutants.
In practice, this means that PIT does not create changes that clearly depend on the meaning of an entire fragment of the program, but on the pattern recognized by a specific mutator.
This is significant, because it is precisely beyond this area that new operators generated by LLMs may appear, which can better simulate real bugs in code.
The limited diversity of transformations in the classical approach therefore constitutes one of the main reasons for investigating LLMs as mutant generators.

---

## LLMs in Mutation Testing

Classical mutation operators rely on a finite, predefined set of operators.
For this reason, the scope of the mutants they generate is limited to the changes implemented by these operators.
In contrast, LLMs constitute a much broader class of tools, since they generate code on the basis of statistical dependencies learned from large datasets.
In applications related to mutation testing [6], properties such as the ability to take context into account, the ability to generate changes similar to real bugs, and the ability to produce syntactically correct code are important.
These properties allow LLMs to be regarded as a tool that can more effectively generate changes in code that reflect real bugs.

### What are LLMs?

Large language models (*Large Language Models*, LLMs) are a class of deep learning models trained on vast datasets.
Their operation is based on modeling dependencies between elements of a sequence and on predicting the most probable next token on the basis of the preceding text.
Contemporary LLMs are based on the transformer architecture, which allows them to take into account relations between distant input elements and to process long passages of text in a coherent manner.
In practice, this enables the generation, completion, summarization, and transformation of content, including code, which is treated as structured text subject to syntactic rules, type dependencies, and implementation patterns.
In the context of mutation applications, they are able to generate changes that are formally correct at a given place in the code, while at the same time they may lead to a different behavior of the program.

### Applications of LLMs as Mutant Generators

In software engineering, LLMs are used for the analysis, generation, and modification of code.
This includes completing implementations, explaining the operation of existing code fragments, creating documentation, preparing tests, and supporting code review.
A common feature of these applications is that they operate on code fragments whose correctness depends not only on individual syntactic elements, but also on the relations between statements, types, and control flow.

The same property is relevant in mutation testing, where it is important to generate changes that can be applied at a specific place in the program and that can affect its behavior.
For this reason, LLMs may be considered an effective tool for generating mutants in code.
The model receives a fragment of the program and a prompt describing the expected transformation.
This approach makes it possible to generate mutants without the need to define in advance every mutation rule as a separate operator.
Instead, the model uses the context, the relations between code statements, and its training data.

### Advantages and Limitations of LLMs in Mutation Testing

The application of LLMs in mutation testing opens new possibilities for generating mutants that are not limited to the classical catalog of operators.
The most important advantage of this approach is greater flexibility in creating changes that are adapted to the context of the program.
This may lead to greater diversity of the analyzed defects and to the generation of mutants that are closer to real bugs.
This approach may also be useful when the goal is to generate a smaller number of changes, but with greater diagnostic value.

However, the limitations of this approach result from the lower predictability of the generation process itself compared with classical operators.
The generated mutants depend to a large extent on the model, the prompt, and the execution parameters, and the changes themselves may turn out to be non-compilable or duplicated.
In this respect, the use of LLMs in mutation testing requires additional filtering and validation.

---

## Experimental Data and Metrics

Before we proceed to a detailed description of the experiment, it is first necessary to answer the question of how to assess whether the mutants generated by LLMs are in fact better than classical mutants.
Such an assessment requires a dataset of real bugs against which the degree of realism of the mutants can be analyzed, as well as the application of appropriate comparative metrics.
In this chapter, the set of defects used in the study will be presented, and then the metrics used to determine the similarity of a mutant to a real bug will be defined.

### Dataset of Real Bugs

When assessing software quality, the analysis of a set of documented, real defects that actually occurred in production code, were reported, and were subsequently fixed by developers is crucial.
These sets, known as bug repositories, differ from standard test suites because they store three key components for each fault.
First, there is the "faulty version" of the code, which contains the defect in its original state, before it is fixed.
Second, we have the "fixed version" of the code, in which the fault has been resolved in a way that allows the behavior of the program before and after the fix to be compared.
Third, there are "unit tests" that fail when run on the faulty version and pass on the fixed version.
This structured approach makes it possible to reproduce the behavior of the program with the existing fault and to compare it with the behavior of the generated mutant.

The data source in this study is **Defects4J** in version 3.0.1 [3]. 
Defects4J is a set of 854 faults from 17 open-source Java projects, which has been maintained by researchers since 2014.
For each fault, we have access to the version of the code with the fault and to the fixed version.
Moreover, to facilitate the analysis, a list of modified classes is available, showing which files were changed in the corrected version.
A set of test names is also available, together with the possibility of automatically compiling and running the tests without manual configuration of the environment.
Each fault was reported in an issue tracking system and then fixed in a single commit. 
The code of each fault was manually minimized in such a way as to remove changes that were not related to the defect, such as refactoring, that is, new features.
According to the documentation, for each fault there is at least one test that always fails, regardless of the order in which the tests are invoked.

Table 5.1: Dataset of real defects from Defects4J

| Identifier      | Project                | Number of active bugs  | IDs of active bugs                |
|-----------------|------------------------|------------------------|-----------------------------------|
| Chart           | jfreechart             | 26                     | 1-26                              |
| Cli             | commons-cli            | 39                     | 1-5, 7-40                         |
| Closure         | closure-compiler       | 173                    | 1-62, 64-92, 94-120, 122-176      |
| Codec           | commons-codec          | 18                     | 1-18                              |
| Collections     | commons-collections    | 27                     | 1-9, 11-28                        |
| Compress        | commons-compress       | 47                     | 1-47                              |
| Csv             | commons-csv            | 16                     | 1-16                              |
| Gson            | gson                   | 18                     | 1-18                              |
| JacksonCore     | jackson-core           | 25                     | 1-16, 18-26                       |
| JacksonDatabind | jackson-databind       | 108                    | 1-25, 27-33, 35-64, 66-88, 90-112 |
| JacksonXml      | jackson-dataformat-xml | 6                      | 1-6                               |
| Jsoup           | jsoup                  | 90                     | 1-8, 10-16, 18-24, 26-93          |
| JxPath          | commons-jxpath         | 22                     | 1-22                              |
| Lang            | commons-lang           | 61                     | 1, 3-17, 19-24, 26-47, 49-65      |
| Math            | commons-math           | 104                    | 1-11, 13-103, 105-106             |
| Mockito         | mockito                | 37                     | 1-25, 27-38                       |
| Time            | joda-time              | 26                     | 1-20, 22-27                       |
| **Total**       |                        | **843**                | -                                 |

The projects cover different types of applications, such as auxiliary libraries (Lang, Math, Collections), parsers (Jsoup, Gson, JacksonCore, JacksonDatabind and Codec), a compiler (Closure), and general-purpose tools (Compress, Csv and Cli).
Such diversity of applications makes it possible to obtain results that do not concern only one type of code, but may form the basis for conclusions of a broader scope.
In the remainder of this chapter, the term defect denotes a single real bug originating from this dataset.

### Types of Mutants

Conducting the study requires defining the sets of mutants on the basis of which the metrics used in the analysis of the research hypotheses will be calculated.
For each metric, one of the following sets of mutants or defects will be used:

- N_generated - the number of all generated mutants (both LLM and classical).
- N_compilable - the number of mutants that can be compiled correctly.
- N_dup_compilable - the number of compilable mutants that have been marked as syntactic duplicates of another mutant or of the original.
- N_useful - the number of "useful" mutants, that is, N_compilable - N_dup_compilable.
- N_killed - the number of mutants killed by at least one test.
- N_survived - the number of surviving mutants, that is, N_compilable - N_killed.
- N_coupled_mutants - the number of useful mutants that are coupled with the test profile of the corresponding defect.
- N_high_ochiai_mutants - the number of useful mutants for which the Ochiai value exceeds the adopted threshold.
- N_new_mutants_LLM - the number of mutants from the LLM table that have no equivalent in the table of classical mutants.

All mutants for which test execution ended in a timeout are not included in the set, in N_useful, or in the N_killed/N_survived counters.

- T_gen_total - the total time of generating mutants from the set N_generated.
- T_end2end_total - the total time of generation and test execution for the mutants from the set N_useful, required for the calculation of the metrics needed for the analysis of the tests.

- N_defects - the number of all analyzed defects.
- N_detected_defects - the number of defects for which at least one useful mutant causes at least one test from the profile of that defect to fail.
- N_ochiai_total - the sum of the mean Ochiai values determined separately for each defect on the basis of the mutants assigned to that defect.
- N_high_ochiai_defects - the number of defects for which the mean Ochiai value exceeds the adopted threshold.

In the remainder of the thesis, the term "mutant" denotes an element of the set of useful mutants (N_useful), unless stated otherwise.

#### Compilable mutants

A compilable mutant is a version of the code that passes the compilation stage correctly after the mutation has been introduced.
This means the absence of structural and syntactic errors, type mismatches, and missing symbols that would prevent the tests from being run on the modified code.
In the study, all generated mutants, both classical and generated by LLMs, are subjected to a compilation attempt in the project configuration.
Non-compilable mutants do not take part in the metrics based on running tests, because tests cannot be run on them.

The metric is defined as the number of mutants that can be compiled, divided by the total number of generated mutants.
```
Compilability Mutation Rate (CMR) = N_compilable / N_generated
```

This metric will be used to calculate the number of mutants that can be used in testing, because an LLM cannot guarantee correct generation of mutants.
It will be needed to assess the stability of mutant generation by LLMs, and also to compare with classical mutants, which, for some classical tools, are characterized by a very high compilability of 100%.

#### Duplicate mutants

A duplicate mutant is a mutant that is syntactically identical to another mutant or to the original code.
Such mutants do not introduce new behavior and do not contribute new data to the analysis, because their effect has already been taken into account.
Before the metrics are calculated, they are removed from the set so that they do not inflate the results of some metrics.

The algorithm for identifying duplicates consists in comparing the normalized code representation of a generated mutant with the original code and with the mutants that already exist.
If two mutant representations are identical to each other, both mutants are treated as duplicates of the same modification.
If a mutant is identical to the original, it is marked as a duplicate.
After they are removed, a set of unique mutants remains, which, together with the compilability condition, forms the basis for calculating further metrics.

```
Duplication Mutation Rate (DMR) = N_dup_compilable / N_compilable
```

This rate shows what proportion of the compilable mutants are duplicates.

#### Equivalent mutants

An equivalent mutant is a mutant that, despite syntactic differences, behaves in the same way as the original code.
This means that no test is able to detect the introduced change, because it does not lead to an observable difference in the behavior of the code.
There is no universal algorithm for recognizing equivalent mutants, because this problem is undecidable in the general case; therefore, approximate metrics based on test results will be applied in the analysis.
Compilable and non-duplicated mutants that survive the entire available test suite are regarded as equivalent mutants.
The approach gives approximate results, because mutants may survive the tests due to insufficient code coverage rather than due to actual semantic equivalence.
This approach does not give exact results, but it makes it possible to compare the efficiency of mutant generation, which in our case is sufficient.

```
Equivalent Mutation Rate (EMR) = N_survived / N_useful
```

### Metrics and Evaluation Criteria

The assessment of mutants is based on three most important criteria: the degree of diversity with respect to the mutants generated by LLMs and by classical tools, the level of similarity to real bugs in the code, and the efficiency of mutant generation, taking into account the cost and the time required to generate them.

In the remainder of this chapter, the term "mutant" denotes a compilable and non-duplicated mutant.

#### LLM New Mutant Rate

*LLM New Mutant Rate* (LLM-NMR) measures the proportion of mutants generated by LLMs that have no equivalent among classical mutants.
This rate makes it possible to assess whether LLMs generate new types of mutants that are absent from the catalog of classical operators.

An LLM mutant is counted as new when it simultaneously meets the following conditions:
1. It does not repeat any change introduced by a classical mutant on the same line of code (no syntactic equivalent after normalization).
2. No classical mutant causes the same set of failing tests (no equivalent in the test profile).

```
LLM-NMR = N_new_mutants_LLM / N_useful(LLM)
```

A high value of the rate means that the LLM generates many mutants absent from the classical catalog, while a low value means that the generated mutants overlap to a considerable extent with the existing classical operators.

#### Real Bug Detection Rate

*Real Bug Detection Rate* (RBDR) measures the proportion of real defects for which at least one mutant can be found that shows partial agreement of its test profile with the given defect.
The key element of this metric is the comparison of two sets of tests: the test profile of the mutant and the profile of the defect.
The profile of a mutant is defined as the set of tests that fail after the mutation is introduced, while the profile of a defect covers the tests that fail for the version of the code with the bug but pass for the fixed version.
For example, if the profile of a defect contains tests `T1` and `T2`, and there exists a mutant causing the failure of test `T1`, then such a real defect is regarded as detected. 

```
RBDR = N_detected_defects / N_defects
```

A high RBDR value means that for many real defects there are mutants that cause at least some of the same tests to fail, which indicates that they reflect the behavior of real bugs.

#### Average Ochiai Rate

*Average Ochiai Rate* (AOR) measures the extent to which mutants overlap with the test profiles of real defects.
The key aspect of the evaluation is the comparison of two test sets: the profile of the mutant and the profile of the defect.
In contrast to `RBDR`, which is a binary metric, `AOR` reflects the degree of this dependency.
The larger the part of the tests that detect the defect and are also contained in the profile of the mutant, the higher the value of this metric.

```
AOR = N_ochiai_total / N_defects
```

A higher value of `AOR` means that the failure profiles of mutants are closer to the test profiles of real defects.

#### High Average Ochiai Rate

*High Average Ochiai Rate* (HAOR) measures the proportion of defects for which the average value of the Ochiai coefficient exceeds the established threshold of `0.8`.
The key aspect of this metric is the identification of defects for which most mutants show a high degree of similarity to real bugs, which means that the set of mutants reflects their behavior well.
In contrast to AOR, which averages the Ochiai values over all defects, HAOR shows the proportion of defects that meet the criterion of high agreement.

```
HAOR = N_high_ochiai_defects / N_defects
```

A higher value of `HAOR` means that, for a larger part of the defects, the generated set of mutants is very similar to the real defects.

#### High Ochiai Mutant Rate

*High Ochiai Mutant Rate* (HOMR) measures the proportion of mutants for which the Ochiai coefficient value exceeds the established threshold of `0.8`.
The key aspect of this metric is the identification of mutants that individually show a high degree of similarity to real bugs.
In contrast to AOR and HAOR, which analyze similarity at the level of defects, HOMR makes it possible to determine what proportion of the generated mutants represents real bugs, excluding those mutants that do not reflect the behavior of real defects.

```
HOMR = N_high_ochiai_mutants / N_useful
```

A higher value of `HOMR` means that a larger part of the generated mutants shows a high similarity to real bugs.

#### Coupling Rate

*Coupling Rate* (CR) measures the proportion of useful mutants for which a link can be found with the test profile of the real defect for which the given mutant was generated.
The key element of the evaluation is the comparison of two test sets: the profile of the mutant and the profile of the defect.
A mutant is related to a defect if it causes at least one test from the profile of that defect to fail.

```
CR = N_coupled_mutants / N_useful
```

In contrast to `RBDR`, which assesses coverage from the perspective of defects, `CR` shows what proportion of mutants is actually related to the behavior of bugs in the program.

#### Average Mutant Generation Time

*Average Mutant Generation Time* (AMGT) measures the average time required to generate a single mutant.
The evaluation is based on the total time of the generation stage and the total number of generated mutants.
For LLMs, this time covers the period from sending a query to the model until a complete response is received.

```
AMGT = T_gen_total / N_generated
```

A lower value of `AMGT` means faster production of individual mutants and a lower time cost of the mutant generation stage.

#### Cost per Useful Mutant

*Cost per Useful Mutant* (CPUM) measures the time cost of obtaining one useful mutant, that is, a mutant that is compilable and not a duplicate.

```
CPUM = T_end2end_total / N_useful
```

A lower value of `CPUM` means that the given approach generates mutants suitable for further execution and analysis more quickly.

### Aim of the Thesis and Research Questions

The aim of this thesis is to verify whether LLMs can generate new mutants that cannot be obtained using classical mutation operators.
In addition, the thesis analyzes whether these generated mutants are closer to the real defects of the program than mutants generated with classical tools, and what the costs and limitations of the LLM-based approach are.

The study answers three research questions:

RQ1 - Is it possible to generate new mutants using LLMs that go beyond the classical catalog of mutation operators?

The question concerns diversity: whether LLMs can, at all, go beyond the defined catalog of classical mutation operators.
It is answered by the *LLM New Mutant Rate* (LLM-NMR) metric, which measures the proportion of LLM mutants that have no equivalent among the classical mutants generated for the same defect.
A high LLM-NMR value means that the LLM generates new mutants that are not available in the classical catalog.

RQ2 - Are LLM mutants closer to real defects than classical mutants?

The question concerns realism: whether LLM mutants trigger test failures similar to those triggered by a real bug.
It is answered by three metrics. *Real Bug Detection Rate* (RBDR) measures the proportion of the analyzed defects for which there is at least one mutant with a profile matching the defect.
*Average Ochiai Rate* (AOR) expresses the average degree of similarity between the test profile of a mutant and the profile of a real defect.
*Coupling Rate* (CR) measures the proportion of all mutants that are related to the test profile of their corresponding defect.
Taken together, the analysis of RBDR, AOR and CR makes it possible to assess which approach generates mutants that better simulate the real defects of programs.

RQ3 - Are mutants generated by LLMs more efficient than their close classical counterparts?

The question concerns efficiency: what it costs to obtain a mutant for running tests, how large the proportion of mutants rejected during filtering is, and what time cost is needed to generate a set of mutants.
The answers to these questions are provided by the metrics *Compilability Mutation Rate* (CMR), *Duplication Mutation Rate* (DMR) and *Equivalent Mutation Rate* (EMR).
These metrics describe, respectively, the proportion of mutants that passed compilation, the proportion of syntactic duplicates among compilable mutants, and the proportion of useful mutants that were not killed by the entire test suite.
The cost indicators, such as *Average Mutant Generation Time* (AMGT) and *Cost per Useful Mutant* (CPUM), measure, respectively, the average time needed to generate a single mutant and the effective cost of obtaining one useful mutant, taking into account losses at the filtering stage.

Table 5.2: Definition of metrics

| Metric | Abbreviation | What it measures | Related RQ |
|---|---|---|---|
| LLM New Mutant Rate | LLM-NMR | Proportion of LLM mutants with no equivalent among classical mutants | RQ1 |
| Real Bug Detection Rate | RBDR | Proportion of defects for which at least one related mutant exists | RQ2 |
| Average Ochiai Rate | AOR | Average degree of similarity between the test profiles of a mutant and a defect | RQ2 |
| High Average Ochiai Rate | HAOR | Proportion of defects for which the average Ochiai value exceeds the established threshold | RQ2 |
| High Ochiai Mutant Rate | HOMR | Proportion of mutants for which the Ochiai value exceeds the established threshold | RQ2 |
| Coupling Rate | CR | Proportion of mutants related to the profile of their corresponding defect | RQ2 |
| Compilability Mutation Rate | CMR | Proportion of generated mutants that passed compilation | RQ3 |
| Duplication Mutation Rate | DMR | Proportion of syntactic duplicates among compilable mutants | RQ3 |
| Equivalent Mutation Rate | EMR | Proportion of mutants surviving the full test suite | RQ3 |
| Average Mutant Generation Time | AMGT | Average time to produce one mutant | RQ3 |
| Cost per Useful Mutant | CPUM | Effective cost of obtaining one useful mutant | RQ3 |

The research questions are complementary to one another: RQ1 examines diversity, RQ2 examines realism, and RQ3 examines the efficiency of the generation process.

---

## Experimental Assumptions and Methodology

The purpose of this experiment is to compare the effectiveness of mutants generated by language models with classical generation methods.
Accordingly, for each analyzed defect [3], a set of mutants is generated, and the tests are run on these mutants; these tests form the basis for further calculations and the interpretation of the metrics.
While the tests are run, the following data are collected for each mutant: the test results, the time required for generation and execution, together with information on compilation failures, code execution errors and mutant duplicates.
The collected dataset makes it possible to compute all defined metrics and to take into account the cost, the quality and the similarity to real defects, as well as to assess the effectiveness of different approaches to test analysis in software development.

### Generation of Mutants

The first stage of the experiment is the generation of classical mutants and LLM mutants for each defect from the list of active bugs in the Defects4J dataset.
At this stage, the classes modified to repair the defect are identified, and then the fragments of code in these classes that are directly related to the fix.
For this purpose, the *faulty* and *fixed* versions are compared using the diff command built into Defects4J, which makes it possible to determine the changed and added lines of code.
On the basis of the determined difference, the area for mutant generation is determined, limited by the language constructs used in the code.
It covers primarily the methods and constructors of the class whose scope overlaps with at least one line modified in the fixed version relative to the faulty version.
If the modification itself is not located directly inside the body of a method, the corresponding static or instance initialization blocks are also taken into account.
This approach limits the mutation area only to those fragments of code that are of greatest importance from the point of view of real bugs, which makes it possible to analyze only the code relevant to a specific defect, rather than the entire class.
Moreover, this approach ensures comparability between classical mutants and mutants generated by large language models, because both methods operate on the same set of input data.

In the classical approach to mutant generation, the PIT tool is used, with a modification of its original source code [7].
The extension makes it possible to save a mutant in the same form in which mutants generated by language models are saved.
Sharing a unified structure of mutants makes it possible to compare mutant generation under identical conditions, without optimization at the bytecode level for a specific language.
Moreover, PIT has a fundamental limitation: it runs tests only until a mutant is "killed", which does not allow a complete test profile to be obtained for each mutant.
To circumvent this limitation, a modified version of PIT was used, which saves mutants in a suitable format, making it possible to run the tests subsequently in an isolated environment and to collect metrics.
Classical generation proceeds in several steps.
First, the fixed version and the faulty version of a given defect are prepared, after which the fixed version is compiled for the whole defect.
Next, the selected input units are grouped by class and passed to PIT.
The generated mutants are saved by the modified reporting mechanism in a form containing the line number of the code, the source line of the code before the change and after the change, and the name of the operator as in the PIT documentation [1].

In the study, two quantized models, `gemma4-26b-A4` and `qwen3.6-35b-A3`, are used as the representatives of the LLM approach; they will be run on an Ollama server in the GGUF format.
The `gemma4-26b-A4` model is based on the official Google weights in the BF16 format, with a Mixture of Experts (MoE) architecture.
It has 25.2 billion parameters, of which only 3.8 billion are activated when processing a token.
The final size of the model after the applied Q6_K quantization is 23 GB.
The second model, `qwen3.6-35b-A3`, is based on the official BF16 weights from Alibaba and on the MoE architecture.
In this case, the model has 34.7 billion parameters, and the number of active parameters during generation is 3 billion.
The size of the model after applying Q6_K quantization is 29 GB.
Both models offer a context length of 131072 tokens, which, after normalization of the input data, guarantees that the entire context is preserved during mutant generation.
One of the key features of both models is the MoE architecture, which activates only part of the available parameters during generation, which makes it possible to achieve a several-fold reduction in computational costs compared with models that activate all parameters.

In the LLM-based approach to mutant generation, each code fragment is treated as a separate input unit for mutant generation.
This approach was applied in order to normalize the input data and to maintain a balance between the context length and the efficiency of data processing.
For each unit, a dynamic prompt is created, containing the source code with line numbers, few-shot examples of mutants, and an instruction specifying the output format in which the results are to be returned.
After generation is complete, duplicate marking is performed, covering mutants that repeat earlier generated changes or correspond to the original code.
Both models are designed to work on hardware with at least 36 GB of memory, which makes it possible to run the models both on a local workstation and on basic AI hardware, which is relevant to the assessment of the costs of mutant generation in production use.
All generation takes place in an isolated environment, which is a server based on a Mac mini with an M4 Pro chip, a 14-core CPU, a 20-core GPU and 48 GB of unified RAM shared by the CPU and GPU.
The unified memory architecture enables efficient use of the available resources by the language models.
Combined with the Apple Silicon architecture, the solution makes it possible to use hardware acceleration of computations and the optimized libraries used by the Ollama tool, which ensures a stable environment.

### Course of the Experiment

The experiment was designed in a repeatable manner and carried out according to the same algorithm.
First, for each studied defect, sets of mutants are generated: classical mutants and LLM mutants for each of the analyzed models.
Next, each mutant is assigned a unique identifier and metadata, and it may be marked as a duplicate if it is identical to another mutant or to the original.
Then, each mutant undergoes a verification procedure to check whether the mutation can be applied in the code, after which it is compiled.
Each individual test run on a mutant provides not only information on whether the given mutant was killed or survived, but also a set of metrics needed for the further analysis of the effectiveness of LLMs in generating mutants.
For example, such data include the status of mutation application, the compilation result, the test profile, and the time required for compilation and test execution.
This approach makes it possible to compare both mutant generation methods under the same experimental conditions.
After the generation stage and the test execution are completed, the results are organized by the analyzed defect and the type of mutant.
As a result of this process, a structured dataset is produced that contains all the data necessary for calculating the defined metrics and for the analysis.

---

## Analysis of Results and Conclusions

The results of the study are presented in the context of the research hypotheses, based on the collected data on mutants and on test profiles for real defects.
The analysis compares mutants generated with the classical PIT tool and mutants generated by the LLM models.
Test suites were run for all mutants, which made it possible to collect comparable metrics.
The presentation of results covers the general statistics of the experiment, the analysis related to the individual research hypotheses, and a discussion of the significant limitations.

### General Statistics of the Experiment

The study was conducted on all *843 defects* from the Defects4J 3.0.1 dataset, covering 17 projects in various domains.
In total, *159,970 mutants* were generated.

Table 7.1: General quality metrics of the mutants

| Metric                         | PIT     | Gemma4-26b-A4 | Qwen3.6-35b-A3 |
|--------------------------------|---------|---------------|----------------|
| Number of Mutants              | 76,648  | 40,426        | 39,410         |
| Compilability Mutation Rate    | 100.00% | 88.00%        | 88.15%         |
| Duplication Mutation Rate      | 0.00%   | 7.24%         | 10.11%         |
| Equivalent Mutation Rate       | 31.43%  | 30.40%        | 28.94%         |
| LLM New Mutant Rate            | NA      | 13.75%        | 15.23%         |
| Real Bug Detection Rate        | 98.70%  | 97.98%        | 98.34%         |
| Average Ochiai Rate            | 22.66%  | 23.57%        | 24.37%         |
| Coupling Rate                  | 29.28%  | 36.10%        | 37.35%         |
| High Average Ochiai Rate       | 2.14%   | 2.14%         | 3.08%          |
| High Ochiai Mutant Rate        | 4.51%   | 6.94%         | 7.45%          |
| Average Mutant Generation Time | 0.047s  | 1.280s        | 2.422s         |
| Cost per Useful Mutant         | 22.44s  | 30.15s        | 29.68s         |

### RQ1 - Diversity and Novelty of LLM Mutants

Is it possible to generate new mutants using LLMs that go beyond the classical catalog of mutation operators?

The LLM-NMR metric measures the proportion of useful LLM mutants that have no counterpart among PIT mutants, either syntactically or in terms of the test profile.
Only mutants on code lines where PIT also generated at least one mutant are counted.

| Model          | Comparable useful mutants | New mutants  | LLM-NMR    |
|----------------|---------------------------|--------------|------------|
| Gemma4-26b-A4  | 32,015                    | 4,402        | **13.75%** |
| Qwen3.6-35b-A3 | 29,974                    | 4,565        | **15.23%** |
| Total          |                           | **8,967**    |            |

This means that 13.75% of the useful mutants of the Gemma4-26b-A4 model and 15.23% of the Qwen3.6-35b-A3 model have no counterparts among PIT mutants (neither syntactically nor in terms of the test profile).
The absence of a counterpart means that PIT did not generate a mutant on the given line of code, and not that its operators are unable to generate this kind of transformation.
Some of the new mutants use the known PIT operators, and only a part of them represent transformations that PIT cannot generate.

![LLM-NMR - proportion of new mutants](images_en/rq1_llm_nmr_breakdown.png)

Figure 7.1: LLM-NMR for gemma4 and qwen3.6 and the percentage of non-PIT mutants among useful LLM mutants.

#### Classification of New Mutants by PIT Families

The new mutants were classified according to the four families of classical operators from Chapter 3.
The result shows what share of the mutants uses known transformations of the PIT operators but applied in a location omitted by PIT, and what share generates patterns outside the defined PIT operators.

Table 7.2: New LLM mutants by PIT operator families

| PIT mutant family    | gemma4    | qwen3.6   | Total     | Share     | Mutant kill rate              |
|----------------------|-----------|-----------|-----------|-----------|-------------------------------|
| Design Mutants       | 1,658     | 1,759     | 3,417     | 38.1%     | 96.0%                         |
| Mutants Performed on the Grammar | 582       | 592       | 1,174     | 13.1%     | 94.9%                         |
| Object-Oriented Mutants | 180    | 185       | 365       | 4.1%      | 97.3%                         |
| Integration Mutants  | 99        | 75        | 174       | 1.9%      | 98.3%                         |
| **New patterns**     | **1,883** | **1,954** | **3,837** | **42.8%** | **96.1%**                     |
| **Total**            | **4,402** | **4,565** | **8,967** | **100%**  |                               |

The result reveals that, of the 8,967 new mutants, 57.2% (5,130) belong to the transformation families of PIT, but in contexts or code locations that the deterministic PIT rules did not take into account.
Only the remaining 42.8% of mutants (3,837) implement patterns that PIT does not have in any of its operator groups.

![Distribution of new LLM mutants by PIT families](images_en/rq1_pit_family_distribution.png)

Figure 7.2: Distribution of new LLM mutants by PIT operator families

![Kill rate of new mutants by PIT family](images_en/rq1_kill_rate_by_family.png)

Figure 7.3: Kill rate of new LLM mutants by operator family

#### Mutation Patterns Outside PIT

In total, 3,837 new LLM mutants (42.8%) do not correspond to any PIT operator.
The breakdown of these patterns is presented below, together with the justification for why PIT does not cover them.

Table 7.3: Mutation patterns outside PIT

| Category                             | Count  | Share  | Why it is new                                                                                        |
|--------------------------------------|--------|--------|------------------------------------------------------------------------------------------------------|
| Null value substitution              | 658    | 17.1%  | PIT does not replace a call argument with null                                                       |
| Method call name change              | 532    | 13.9%  | PIT does not replace the name of one method with another                                             |
| Negation of a logical expression     | 474    | 12.4%  | PIT does not negate boolean variables or the results of method calls                                 |
| Argument substitution                | 373    | 9.7%   | PIT does not modify the values of individual call arguments                                          |
| Change of call wrapping              | 329    | 8.6%   | PIT may remove a call, but it neither adds nor removes wrappers around arguments                     |
| Change of assignment value           | 306    | 8.0%   | PIT does not replace a complex expression on the right-hand side of an assignment                    |
| Removal of negation                  | 299    | 7.8%   | PIT does not remove an existing negation from a conditional expression                               |
| Replacement of enumeration constant  | 175    | 4.6%   | PIT operates only on numeric literals; it does not cover symbolic constants and enums                |
| Replacement of expression with boolean constant | 105 | 2.7% | PIT does not replace a sub-expression inside a complex condition                                  |
| Change of string literal             | 97     | 2.5%   | PIT does not cover text literals                                                                     |
| Change of boolean literal            | 87     | 2.3%   | PIT operates only on return statements, not on assignments                                           |
| Reordering of arguments              | 60     | 1.6%   | PIT does not permute the arguments of a call                                                         |
| Removal of null value                | 60     | 1.6%   | PIT does not replace a null value with a contextual expression                                       |
| Change of control flow               | 57     | 1.5%   | PIT does not change the break/continue keywords; it does not replace while with if                   |
| Change of instanceof expression      | 40     | 1.0%   | PIT does not cover instanceof expressions; there is no operator that changes the type in instanceof  |
| Swapping branches of a ternary expression | 31 | 0.8%  | PIT does not swap the true/false branches of a ternary expression                                   |
| Replacement of exception class       | 28     | 0.7%   | PIT does not replace an exception class with another exception class                                 |
| Change of array index                | 22     | 0.6%   | PIT does not swap array indices                                                                      |
| Change of comparison semantics       | 21     | 0.5%   | PIT does not replace .equals() with == or with an equals() call with reversed arguments              |
| Commenting out of a statement        | 19     | 0.5%   | PIT does not comment out statements but removes or replaces them; inserting `//` is a new operator   |
| Swapping of operands                 | 18     | 0.5%   | PIT Math changes the arithmetic operator, not the order of operands (a − b -> b − a)                 |
| Replacement of implementation class  | 16     | 0.4%   | PIT does not replace a concrete implementation class (e.g., LinkedHashMap -> LinkedHashMap without args) |
| Change of modifier                   | 13     | 0.3%   | PIT does not modify access keywords or field modifiers (private -> public, final removed)           |
| Self-assignment                      | 8      | 0.2%   | PIT does not replace expressions with an assignment of the variable itself (x = method(x) -> x = x) |
| Swapping sides of an assignment      | 6      | 0.2%   | PIT does not swap the left and right sides of an assignment (x = y -> y = x)                         |
| Change of variable type              | 3      | 0.1%   | PIT does not change the declared type of a variable (boolean -> Boolean)                             |

**1. Null value substitution** (17.1%, n = 658)

The LLM replaces one of the arguments of a method call with the value `null`.
Such a mutant checks whether the code correctly handles the absence of a value when an argument is passed.
PIT may return `null` as the result of a method call, but it does not replace a call argument with the value `null`.

```java
// PRE  (CLI_1)
Option key = resolveOption(opt);
// POST
Option key = resolveOption(null);
```

```java
// PRE  (CLI_13)
commandLine.addValue(option, token);
// POST
commandLine.addValue(null, token);
```

**2. Method call name change** (13.9%, n = 532)

The LLM replaces the name of a method with another name, keeping the object and the arguments of the call.
It applies both to simple calls and to methods within complex expressions.
PIT may remove a call or replace the whole call with an argument, but it cannot use a different method.

```java
// PRE  (CHART_1)
int seriesCount = dataset.getRowCount();
// POST
int seriesCount = dataset.getColumnCount();
```

```java
// PRE  (CLI_1)
if (opt.equals(option.getOpt()))
// POST
if (opt.contains(option.getOpt()))
```

**3. Negation of a logical expression** (12.4%, n = 474)

The LLM adds `!` before a boolean variable or a method call that returns a boolean value.
PIT operates only on relational operators (`==`, `<`, `>`) or on numeric values; it cannot negate boolean variables or the results of method calls.

```java
// PRE  (CLI_11)
if (option.hasArg() && option.hasArgName())
// POST
if (option.hasArg() && !option.hasArgName())
```

```java
// PRE  (CLOSURE_4)
boolean resolved = resolveViaRegistry(t, enclosing);
// POST
boolean resolved = !resolveViaRegistry(t, enclosing);
```

**4. Argument substitution** (9.7%, n = 373)

The LLM replaces the value of one argument within the call with another value, keeping the method name and the remaining arguments unchanged.
PIT replaces the entire call with one of the arguments, but it cannot modify individual arguments.

```java
// PRE  (CHART_2)
double lower = getLowerBound(series, item);
// POST
double lower = getLowerBound(series, 0);
```

**5. Call wrapping change** (8.6%, n = 329)

The LLM removes or adds a wrapper method call around an argument.
PIT may remove an entire method call, but it does not change the nesting structure of the arguments.

```java
// PRE  (CLI_8)
sb.append(rtrim(text));
// POST
sb.append(text);
```

```java
// PRE  (CLI_8)
sb.append(rtrim(text.substring(0, pos))).append(defaultNewLine);
// POST
sb.append(text.substring(0, pos)).append(defaultNewLine);
```

Such a mutant simulates the omission of normalization of input parameters, e.g., the call `rtrim()` removes trailing whitespace.

**6. Assignment value change** (8.0%, n = 306)

The LLM replaces the complex expression on the right-hand side of an assignment with another contextual expression.
No PIT operator produces this pattern for complex expressions.

```java
// PRE  (CLI_15)
final Set triggers = option.getTriggers();
// POST
final Set triggers = new HashSet();
```

**7. Negation removal** (7.8%, n = 299)

The LLM removes `!` from a conditional expression, a pattern that is the inverse of negation.
PIT changes relational operators, but it does not remove an existing `!`.

```java
// PRE  (CLI_20)
if (!options.hasOption(opt) && stopAtNonOption)
// POST
if (options.hasOption(opt) && stopAtNonOption)
```

```java
// PRE  (CLI_22)
if (stopAtNonOption && (currentOption == null || !currentOption.hasArg()))
// POST
if (stopAtNonOption && (currentOption == null || currentOption.hasArg()))
```

Such a mutant checks whether the tests cover the sub-expressions of a compound condition independently.

**8. Enumerated constant replacement** (4.6%, n = 175)

The LLM replaces one constant value with another from the same class.
PIT modifies only numeric literals (`int`, `long`, `float`, `double`), but it does not cover symbolic constants or enum values.

```java
// PRE  (CHART_2)
double minimum = Double.POSITIVE_INFINITY;
// POST
double minimum = Double.NEGATIVE_INFINITY;
```

```java
// PRE  (CHART_12)
this.dataExtractOrder = TableOrder.BY_COLUMN;
// POST
this.dataExtractOrder = TableOrder.BY_ROW;
```

**9. Replacement of an expression with a boolean constant** (2.7%, n = 105)

The LLM replaces a sub-expression of a compound condition with the value `true` or `false`.
PIT replaces the entire condition of an `if` statement, not a part of it; for example, `if (a && b)` -> `if (true)` is a complete removal of the condition.
Here, only one of the compound expressions is replaced by a constant.

```java
// PRE  (CLI_22)
if (stopAtNonOption && (currentOption == null || !currentOption.hasArg()))
// POST
if (true && (currentOption == null || !currentOption.hasArg()))
```

```java
// PRE  (CLOSURE_6)
if (ownerFn.isInterface() && ...)
// POST
if (true && ...)
```

**10. String literal change** (2.5%, n = 97)

The LLM changes the value of a string literal within an expression.
PIT handles only numeric types, may return an empty string as the result of a method, but does not change literals in the code.

```java
// PRE  (CLI_30)
|| "true".equalsIgnoreCase(value)
// POST
|| "false".equalsIgnoreCase(value)
```

```java
// PRE  (CLOSURE_9)
filename = filename.replace("\\", "/");
// POST
filename = filename.replace("/", "\\");
```

**11. Boolean literal change in assignment** (2.3%, n = 87)

The LLM replaces `false` with `true` in an assignment statement.
PIT operates only on `return`, or excludes boolean values in *Inline Constant*.

```java
// PRE  (CLI_31)
required = false;
// POST
required = true;
```

**12. Argument order swap** (1.6%, n = 60)

The LLM reorders the arguments in a method call.
PIT does not perform permutation of arguments.

```java
// PRE  (CHART_1)
LegendItem item = getLegendItem(index, i);
// POST
LegendItem item = getLegendItem(i, index);
```

**13. Null value removal** (1.6%, n = 60)

The LLM replaces the `null` value with a contextual expression.
PIT may set results to null, but not vice versa.

```java
// PRE  (CLI_21)
checkForOption = null;
// POST
checkForOption = trigger;
```

**14. Change of control flow** (1.5%, n = 57)

The LLM changes a control-flow keyword: `break` -> `continue`, `else if` -> `if`, or comments out a statement.
No PIT operator modifies loop keywords or the conditional structure.

```java
// PRE  (CLI_2)
break;
// POST
continue;
```

```java
// PRE  (CLI_5)
else if (str.startsWith("-"))
// POST
if (str.startsWith("-"))
```

**15. Change of instanceof expression** (1.0%, n = 40)

The LLM changes the type or negates an `instanceof` expression.
PIT does not cover type-checking expressions.

```java
// PRE  (CHART_2)
if (includeInterval && dataset instanceof IntervalXYDataset) {
// POST
if (includeInterval && !(dataset instanceof IntervalXYDataset)) {
```

**16. Swapping branches of a ternary expression** (0.8%, n = 31)

The LLM swaps the `true` and `false` branches of an expression (`? a : b` -> `? b : a`).

```java
// PRE  (JACKSONCORE_2)
_inputPtr = negative ? (startPtr + 1) : startPtr;
// POST
_inputPtr = negative ? startPtr : (startPtr + 1);
```

**17. Replacement of exception class** (0.7%, n = 28)

The LLM replaces the class of the thrown exception with another class.
PIT has no operator that modifies the exception type.

```java
// PRE  (COMPRESS_5)
throw new IOException("The stream is closed");
// POST
throw new RuntimeException("The stream is closed");
```

**18. Change of array index** (0.6%, n = 22)

The LLM replaces one array index with another.

```java
// PRE  (JACKSONCORE_1)
return _inputBuffer[_inputPtr];
// POST
return _inputBuffer[_inputPtr + 1];
```

**19. Change of comparison semantics** (0.5%, n = 21)

The LLM replaces a comparison method with another method that has different semantics: `.equals()` ↔ `==`, `.equals()` ↔ `.contains()`.
Replacing `.equals()` with `==` simulates the confusion, in Java, between value equality and reference equality.

```java
// PRE  (CLI_1)
if (opt.equals(option.getOpt()))
// POST
if (opt.contains(option.getOpt()))
```

**20. Commenting out of a statement** (0.5%, n = 19)

The LLM comments out an existing statement instead of, e.g., `break;` -> `// break;` or `@Override` -> `// @Override`.
PIT removes or replaces code, but it never uses comments as a mutation operator.

```java
// PRE  (CLI_2)
break;
// POST
// break;
```

**21. Swapping of operands** (0.5%, n = 18)

The LLM reverses the order of operands in an arithmetic expression: `a - b` -> `b - a`, `rhs / entry` -> `entry / rhs`.
PIT changes the arithmetic operator symbol (e.g. `+` to `-`), but it does not swap operands.

```java
// PRE  (TIME_19)
int diff = offsetPrev - offsetLocal;
// POST
int diff = offsetLocal - offsetPrev;
```

**22. Replacement of implementation class** (0.4%, n = 16)

The LLM replaces a concrete implementation class of an interface with another class that implements the same interface.
PIT does not replace implementation classes.

```java
// PRE  (CLI_7)
StringBuffer buff = new StringBuffer("Missing required option");
// POST
StringBuilder buff = new StringBuilder("Missing required option");
```

**23. Change of modifier** (0.3%, n = 13)

The LLM changes access modifiers in field and class declarations: `private` -> `public`, and removes `final`.
PIT does not touch declaration headers.

```java
// PRE  (CSV_16)
private CSVRecord current;
// POST
public CSVRecord current;
```

**24. Self-assignment** (0.2%, n = 8)

The LLM replaces an expression with an assignment of the left-hand variable to itself (`x = method(x)` -> `x = x`), bypassing the computation.
PIT does not produce this pattern.

```java
// PRE  (CHART_2)
minimum = Math.min(minimum, lvalue);
// POST
minimum = minimum;
```

```java
// PRE  (MOCKITO_23)
abstract class SerializableAnswer implements Answer<Object>, Serializable {
// POST
abstract class SerializableAnswer implements Answer<Object> {
```

**25. Swapping sides of an assignment** (0.2%, n = 6)

The LLM swaps the left-hand and right-hand sides of an assignment: `x = y` -> `y = x`.

```java
// PRE  (CLOSURE_103)
foundType = maybeType;
// POST
maybeType = foundType;
```

**26. Change of variable type** (0.1%, n = 3)

The LLM changes the declared type of a variable or field: `boolean` -> `Boolean` (a primitive type to its object wrapper), which is semantically significant in Java.

```java
// PRE  (MOCKITO_17)
private boolean serializable;
// POST
private Boolean serializable;
```

![Transformation patterns of new mutants](images_en/rq1_beyond_classic_patterns.png)

Figure 7.4: Distribution of transformation patterns of new LLM mutants outside the PIT catalog

#### Answer to RQ1

LLM mutants go beyond the classical PIT catalog.
During the analysis, 26 categories of patterns absent from the PIT catalog were identified.
The largest categories are: null value substitution in method call arguments (17.1%), change of the invoked method name (13.9%), negation of logical expressions (12.4%), argument substitution (9.7%), call wrapping change (8.6%), and assignment value change (8.0%).
All categories have a high kill rate, which confirms their usefulness in mutation testing.

### RQ2 - Similarity of Mutants to Real Defects

RQ2 - Are LLM mutants closer to real defects than classical mutants?

For each useful mutant with a complete test profile, we analyzed how its set of detected tests overlaps with the set of tests that detect the studied defect.
On this basis, each mutant is assigned to one of six categories:

| Category            | Description                                                                                          | Meaning                                                      |
|---------------------|------------------------------------------------------------------------------------------------------|--------------------------------------------------------------|
| **Strong**          | The mutant is killed exclusively by the tests that detect the studied defect                         | The mutant precisely models the defect                       |
| **Strong + Extra**  | The mutant is killed by all tests that detect the defect and, in addition, by other tests            | Covers the defect, but is also sensitive to other parts of the code |
| **Partial**         | The mutant and the defect share some tests, but neither set contains the other                       | Partial similarity to the defect                             |
| **Partial + Extra** | As Partial, but the mutant is also killed by tests not directly related to the defect                | Partial similarity with excess sensitivity                   |
| **Not Subsumed**    | The mutant is killed, but exclusively by tests unrelated to the studied defect                       | Active, but unrelated to the defect                          |
| **Not Detected**    | The mutant survived all tests                                                                        | Equivalent, or too weak to notice the difference             |

The *Strong* and *Strong+Extra* categories together represent the proportion of mutants that directly simulate the studied defect.
This means that the higher their combined share, the better they simulate real bugs in the defects.
*Not Subsumed* mutants improve the overall quality of the tests, but they are not related to the studied defect.
*Not Detected* corresponds to equivalent or too weak mutants.

Table 7.4: Classification of mutant coupling

| Category                  | PIT        | gemma4     | qwen3.6    |
|---------------------------|------------|------------|------------|
| **Strong**                | 4.00%      | 6.09%      | 6.45%      |
| **Strong + Extra**        | 16.34%     | 18.15%     | 19.19%     |
| **Partial**               | 2.38%      | 3.45%      | 3.53%      |
| **Partial + Extra**       | 6.56%      | 8.40%      | 8.19%      |
| **Not Subsumed**          | 39.28%     | 33.51%     | 33.70%     |
| **Not Detected**          | 31.43%     | 30.40%     | 28.94%     |
| **Strong + Strong+Extra** | **20.34%** | **24.24%** | **25.64%** |

LLM mutants show a higher combined proportion of *Strong + Strong+Extra*, which indicates a better simulation of real defects.
This difference is particularly clear in the *Strong* category, because the proportion of coupled mutants rises from 4.00% for PIT to 6.09-6.45% for the LLM models.
At the same time, the *Not Subsumed* category is lower for LLMs (33.51-33.70%) than for PIT (39.28%), which means that LLMs less often generate mutants that are active but unrelated to the studied defect.
Both of these effects indicate that transformations generated by LLMs better simulate real bugs in the defects.

![Classification of mutant coupling with defects](images_en/rq1_coupling_categorization.png)

Figure 7.5: Classification of mutants according to their similarity to real defects

#### Results of the Similarity Metrics

Table 7.5: Similarity metrics of mutants to real defects

| Metric | PIT    | gemma4 | qwen3.6 |
|--------|--------|--------|---------|
| RBDR   | 98.70% | 97.98% | 98.34%  |
| AOR    | 22.66% | 23.57% | 24.37%  |
| CR     | 29.28% | 36.10% | 37.35%  |
| HAOR   | 2.14%  | 2.14%  | 3.08%   |
| HOMR   | 4.51%  | 6.94%  | 7.45%   |

LLM mutants outperform PIT in terms of AOR and HOMR.
RBDR values are similar for all types, which means that almost all studied defects are detected by at least one mutant from each tool.

#### Answer to RQ2

LLM mutants are closer to real defects than the classical PIT mutants.
This is indicated by the higher LLM results on all similarity metrics, and by the combined proportion of the *Strong + Strong+Extra* categories in Coupling Categorization, which is 24.24% (gemma4) and 25.64% (qwen3.6), compared with 20.34% for PIT.
RBDR is similar for all approaches, which means that almost every studied defect is detected by at least one mutant, regardless of the generation method.
The higher CR and HOMR values for LLMs suggest that LLMs trained on real production code containing real bugs can generate mutants that reflect these defects better than the rules defined in PIT. 
A good example is the *Strong* category, where LLM mutants (6.09-6.45%) exceed PIT (4.00%).
In summary, LLM mutants are closer to real bugs in the code.

### RQ3 - Costs and Efficiency of the Approach

RQ3 - Are mutants generated by LLMs more efficient than their closely related classical counterparts?

RQ3 examines the efficiency of mutant generation using LLMs, taking into account the quality of the generated mutants (CMR, DMR, EMR) and the time required to obtain them (AMGT, CPUM).

Table 7.6: Generation quality metrics

| Metric         | PIT     | gemma4 | qwen3.6 | LLM−PIT difference |
|----------------|---------|--------|---------|--------------------|
| CMR            | 100.00% | 88.00% | 88.15%  | −12.00 / −11.85 pp |
| DMR            | 0.00%   | 7.24%  | 10.11%  | +7.24 / +10.11 pp  |
| EMR            | 31.43%  | 30.40% | 28.94%  | −1.03 / −2.49 pp   |
| Mutation Score | 68.57%  | 69.60% | 71.06%  | +1.03 / +2.49 pp   |

PIT generates mutants that are 100% compilable and free of syntactic duplicates, because it is a deterministic tool based on code mutation templates.
The LLM models have a CMR of 88%, which means that every eighth generated mutant is rejected already at the compilation stage.
The DMR is 7.24% (gemma4) and 10.11% (qwen3.6), which means that the models generate a significant proportion of syntactically identical mutants.
This follows from the text generation technology, which is based on the probability distribution of the trained patterns, and leads to repetitiveness of mutations.

#### Generation Time and Cost per Individual Mutant

Table 7.7: Time and cost metrics

| Metric                    | PIT    | gemma4 | qwen3.6 |
|---------------------------|--------|--------|---------|
| AMGT                      | 0.047s | 1.280s | 2.422s  |
| CPUM                      | 22.44s | 30.15s | 29.68s  |
| AMGT multiplier relative to PIT | 1      | **27** | **52**  |

The time needed to generate a single mutant with the LLM models is considerably longer than for PIT; for example, gemma4 takes 1.28 s, qwen3.6 takes 2.42 s, and PIT takes only 0.047 s.
This means that we are dealing with a **27-fold (gemma4) and 52-fold (qwen3.6) increase in generation time** compared with PIT.
The difference results from the amount of computation required for text generation, even when very efficient models are used.

Although the generation time is considerably longer, the CPUM indicator differs much less: 30.15 s for gemma4, 29.68 s for qwen3.6, and 22.44 s for PIT.
The reason is that the CPUM component includes the test execution time, which is common to all approaches, and this results in a 34% increase in the total time cost.
For the models examined, the total generation time for all 40,426 gemma4 mutants was approximately 14.4 h, and for 39,410 qwen3.6 mutants approximately 26.5 h.

#### Answer to RQ3

The LLM models generate mutants more slowly and with lower compilability than PIT (CMR of 88% and 100%, AMGT: 27-52 times higher).
However, the total cost per useful mutant (CPUM) is only 34% higher, because the dominant component of the cost is the test execution time rather than mutant generation.
RQ3 is partially confirmed, since LLMs are more costly and slower in generation, but the total overhead is moderate, which, together with the greater similarity to real bugs, may be more advantageous.

## Summary and Conclusions

The analyzed results of the study indicate that LLM mutants have a significant impact on the effectiveness of mutation testing.
LLMs generate mutants that classical tools are unable to produce, including new types of mutants that are not defined in PIT.
Moreover, the mutants generated by LLMs show a better similarity to real bugs.
This means that the LLM-based approach makes it possible to generate fewer mutants, but of higher value than classical tools.

On the other hand, using LLMs entails a longer generation time and less control over the quality of mutants, e.g., compilation problems.
However, in practice this cost proves to be moderate, because the main constraint remains the test execution time, which is similar for both tools.
As a result, LLMs can be used together with PIT in order to complement the quality of testing in critical modules of the application.
The solution is a hybrid model in which classical tools provide faster mutant generation, while LLMs extend the set of mutants with more realistic and semantically complex cases.
Such a combination enables efficient generation of mutants without a significant increase in costs.

---

## Bibliography

[1] PIT mutators documentation.
URL: https://pitest.org/quickstart/mutators/

[2] Michał Mnich Mutation testing - optimization of the process and practical applications.
URL: https://bip.pwr.edu.pl/fcp/qGBUKOQtTKlQhbx08SlkFTxYCEi8pMgQGS39TCVdbWCECWR1pXhs_W3dN/4/public/bip/doktoraty/mnich_m/rozprawa_doktorska_micha__mnich.pdf

[3] Defects4J: a collection of reproducible bugs in real-world projects.
URL: https://github.com/rjust/defects4j/blob/master/README.md

[4] Paul Ammann and Jeff Offutt Introduction to Software Testing, Cambridge University Press, Cambridge, UK, 2008.
URL: https://lira.epac.to/DOCS-TECH/Engineering%20and%20Management/Software%20Testing/Introduction%20to%20Software%20Testing.pdf

[5] R.A. De Millo, R.J. Lipton, and F.G. Sayward. Hints on test data selection: help for the practicing programmer.
URL: https://www.st.cs.uni-saarland.de/edu/recommendation-systems/papers/Hints_on_Test_Data_Selection-1.pdf

[6] LLMorpheus: Mutation Testing using Large Language Models.
URL: https://arxiv.org/html/2404.09952v2#S1

[7] Pitest: State of the art mutation testing system for the JVM
URL: https://github.com/hcoles/pitest.git

[8] Ollama: Local LLMs
URL: https://ollama.com/batiai/gemma4-26b:q6
URL: https://ollama.com/batiai/qwen3.6-35b:q6

---

## Repositories

Code and research results for mutant generation efficiency
URL: https://github.com/kostkr/analysis-efficiency-mutation-operators-mutants-llms

Defects4J is a collection of reproducible bugs
URL: https://github.com/rjust/defects4j
