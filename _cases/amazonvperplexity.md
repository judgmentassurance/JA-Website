---
title: "Amazon.com Services, LLC v. Perplexity AI, Inc."
index_name: "Amazon v. Perplexity"
doc_type: "Appellate Opinion"
anchor: "amazonvperplexity"
court_line: "9th Cir., No. 26-1444 · Decided August 4, 2026"
date: 2026-08-04
happened: |
  Perplexity developed Comet, a web browser containing an optional agentic AI tool called the Assistant. At a user’s direction, the Assistant could perform tasks such as searching for and purchasing products on Amazon.com. The browser operated locally on the user’s computer. When the Assistant was activated, it analyzed screenshots of the browser display, transmitted relevant information to Perplexity’s servers, received instructions concerning how to proceed, and used those instructions to continue navigating Amazon on the user’s behalf.

  Before Comet’s release, Amazon informed Perplexity that its AI products were not permitted to access the Amazon Store. Amazon repeated that objection after the Assistant began operating on Amazon.com. The dispute also involved Perplexity’s failure to use a user-agent string identifying that the user had activated an AI agent, which would have allowed Amazon to identify and block the Assistant. The parties disputed whether Perplexity later altered the Assistant’s user-agent string after Amazon initially succeeded in detecting and blocking it.

  Amazon sued under the federal Computer Fraud and Abuse Act and California’s Comprehensive Computer Data Access and Fraud Act. The district court granted Amazon a preliminary injunction, finding that Amazon was likely to prove that Perplexity, through Comet, accessed Amazon’s systems without authorization.

  The Ninth Circuit vacated the injunction. It held that, on the record before it, Amazon was unlikely to prove that Perplexity “accessed” Amazon’s computers within the meaning of either statute. The browser running on the user’s computer communicated directly with Amazon’s servers. Perplexity’s servers received screenshots and supplied instructions to the Assistant, but they did not themselves directly enter Amazon’s servers. The court therefore concluded that the user accessed Amazon’s computers with the Assistant functioning as a tool used to carry out the user’s requested acts.

  The court emphasized the narrowness of its decision. It did not establish a general legal regime for agentic AI or decide whether Perplexity could be liable for the Assistant’s conduct under other legal theories. It also expressly left open whether, on a different record or new facts, Perplexity might exercise control over the Assistant in a manner that caused Perplexity itself to gain entry to Amazon’s servers.
matters: |
  The opinion is an early appellate analysis of how existing law attributes legally significant conduct when a person acts through an agentic AI tool.

  The court began with the statutory actor. The CFAA applies to “[w]hoever” intentionally accesses a protected computer. The court reasoned that the statute therefore contemplates access by a person. However sophisticated the Assistant may be, it is software—a tool rather than a person capable of independently satisfying that statutory requirement.

  That did not end the inquiry. The court still had to determine which person, if any, used the Assistant to gain entry to Amazon’s systems. On the record before it, the answer was the user. The user initiated the task and the browser on the user’s computer communicated with Amazon. Perplexity received screenshots and supplied instructions to the Assistant, but those activities did not, by themselves, establish that Perplexity had gained entry to Amazon’s servers.

  The distinction is important for agentic systems. The legally relevant actor cannot necessarily be identified merely by pointing to the entity that developed the AI, the person who initiated the task, or the software that executed particular steps. The applicable law may require evidence sufficient to determine which legally cognizable actor actually performed the conduct specified by the cause of action.

  The court was careful not to convert that conclusion into a general rule of AI responsibility. It expressly reserved whether different facts or a different record could show that Perplexity exercised control over the Assistant in a manner that caused Perplexity itself to gain entry to Amazon’s servers. It likewise declined to address whether Perplexity could be responsible for the Assistant’s conduct under tort law or other legal theories.

  The court’s reliance on the rule of lenity reinforces the narrowness of the holding. Because the CFAA is primarily a criminal statute, the court declined to extend ambiguous statutory language to this novel technological context, particularly where Amazon’s interpretation could potentially expose ordinary users to criminal liability for using an AI assistant.

  The decision therefore does not establish a general allocation of liability among AI providers, users, and affected organizations. It demonstrates something narrower but significant: where liability turns on identifying who performed a legally specified act through an AI system, the factual record concerning human direction, system operation, provider involvement, and technical execution can determine whether the statutory element is satisfied.
relevance: |
  The case presents a concrete attribution problem created by AI-mediated action. The Assistant performed operational steps, the user supplied the objective, Perplexity’s servers supplied instructions, the user’s browser communicated with Amazon, and Amazon was the system owner attempting to prevent the activity. Yet the statute required the court to identify a legally cognizable person who had “accessed” Amazon’s computers.

  Judgment Assurance does not answer that legal question, and the opinion does not impose a general Judgment Assurance-style governance obligation. Its relevance is evidentiary. Determining responsibility required the court to reconstruct the relationship among human authority, automated action, provider involvement, and technical execution.

  A sufficiently developed judgment record can preserve evidence concerning who initiated an AI-mediated action, whose authority supported it, what objective was assigned, what discretion was delegated to the system, what actions the system performed, what role outside providers played, and who retained responsibility for the resulting decision or action.

  The Ninth Circuit’s express reservation is particularly significant: different evidence concerning Perplexity’s control over the Assistant could potentially change who was found to have accessed Amazon’s systems. The legal rule remains specific to the CFAA, but the underlying evidentiary problem extends beyond it. As AI systems increasingly mediate conduct among users, providers, organizations, and third parties, responsibility cannot reliably be reconstructed from the statement that “the AI did it.”

  **The relevant record must permit a decision maker to determine which person did what, through which system, under whose authority, and with what degree of control. That is precisely the kind of attribution evidence Judgment Assurance is designed to preserve.**
---
