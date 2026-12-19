# Make Responsible AI Decisions

## Learning Outcomes

- Identify likely bias and omitted user needs in generated output.
- Minimize sensitive data before using an AI feature.
- Evaluate copyright, transparency, and disclosure questions for the use case.
- Increase review as a design moves toward production.

## Examine the Default

AI output reflects patterns in its training and the context supplied to it. It may reinforce stereotypes, choose a narrow body or language norm, omit assistive-technology needs, or optimize for a familiar user rather than the affected audience.

Ask whose experience is represented, who is missing, what assumptions are hidden, and what harm could result from an incorrect default. Test with real users when the decision affects access or meaningful outcomes.

## Use an Ethical Decision Gate

Before prompting, assess:

- **intent:** what product problem is being solved;
- **input:** what information and assets the tool receives;
- **affected users:** who benefits and who may be harmed;
- **explainability:** whether the team can defend the decision;
- **evidence:** what must be verified independently;
- **reversibility:** how quickly a harmful result can be removed;
- **production risk:** how close the output is to a released experience.

Require stricter review when the output influences health, safety, finance, employment, access, policy, or another consequential domain.

## Minimize Data and Verify Rights

Do not enter secrets, private learner or customer information, regulated data, confidential research, or restricted source code into an AI workflow. Use representative content when possible.

Check the rights of source images, fonts, logos, generated media, and referenced styles. A tool's availability is not proof that an output is licensed for publication.

## Preserve Transparency and Accountability

Disclose AI assistance when it materially affects authorship, trust, or the recipient's understanding. Record the reviewer and the manual changes. Never present an unverified generated claim as established evidence.

Generated content remains provisional until factual, visual, accessibility, and product checks pass.

## Development Note

Accessibility and security cannot be delegated to generation. Implement semantic structure, accessible names, contrast, keyboard and focus behavior, permissions, validation, and safe rendering in the application, then test them with the relevant users and assistive technologies.

## Practice

1. Run an ethical decision gate on one AI-assisted design task.
2. Remove nonessential sensitive data from the prompt.
3. Review generated imagery and copy for bias, unsupported claims, and rights.
4. Define the approval owner and a stop condition for the workflow.
