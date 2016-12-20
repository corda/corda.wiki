Especially at this pre-production stage, developing CorDapps for the Corda platform requires good knowledge of both general programming and Corda. You should be comfortable with the following before embarking on the development of your first CorDapp:

*  **Kotlin (or any other language targeting the JVM)**

   Corda is written 92% in Kotlin, a new language developed by JetBrains. Kotlin is easy to pick up for anyone who knows Java, and you can try it out online [here](try.kotlinlang.org).

   Kotlin also interops very nicely with Java code, so you can also write CordDapps in Java or any other JVM-targeting language.

* **The command line**

   CorDapps can be developed in an IDE, but you should still be familiar with command line basics such as navigating around using `cd`.

* **Git**

   Corda and the CorDapp Template are stored on GitHub. You should be comfortable using Git to clone these repos to your local machine and check out the tags you want to work from. You can learn the basics of Git [here](https://try.github.io).

* **Corda**

   Above all, developing CorDapps will require an understanding of how Corda approaches the goal of achieving consensus between distrusting parties:

 * Start by learning the basic principles of Corda from the [Corda: An Introduction whitepaper](https://docs.corda.net/_static/corda-introductory-whitepaper.pdf) and Richard Gendal Brown's [Introduction to Corda webinar](https://vimeo.com/189951254/3c1236485a)
 * Read more about the technical details of Corda's design in the [Corda technical whitepaper] (https://docs.corda.net/_static/corda-technical-whitepaper.pdf)
 * Run the [CorDapp Template](https://github.com/corda/cordapp-template) and the [demos](https://docs.corda.net/running-the-demos.html)
 * Test your understanding by gradually adding features to the CorDapp Template (e.g. transactions with input states, atomic swaps...)