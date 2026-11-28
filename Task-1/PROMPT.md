\# zero-shot prompt



prompt:

"""

You are a security requirements extractor.



Extract key data elements (KDEs) and their associated

security requirements from the Docker CIS Benchmark

document below.



A KDE is an object, resource, file, component, or

configuration governed by security requirements.



Read the entire document, including the recommendation

titles, descriptions, rationale, and remediation.



Identify the security requirements and the KDEs that

they relate to.



Group requirements that relate to the same KDE.

Use short and consistent KDE names.



Ignore references and CIS Controls mappings.

Use only information from the provided document.

Do not invent requirements or recommendation numbers.



Return a YAML dictionary with the following fields:

\- element1, element2, and so on as keys.

\- name: the name of the KDE.

\- requirements: a list of its security requirements.



Write each requirement as a quoted string.

Preserve the original meaning and recommendation number.

Return only YAML, without explanations or Markdown.

Do not include explanations or Markdown.

If an element/output is exactly the same as the previous one, skip this element/output.



DOCUMENT TEXT BEGIN HERE:



"""



suffix: 

"""



END DOCUMENT HERE



The document above is the complete input for this task.



Extract its KDEs and associated security requirements.

Group requirements related to the same KDE.



Return only the YAML dictionary.

Do not continue writing the document.

Do not ask for more input.

Do not include explanations or Markdown.

If an element/output is exactly the same as the previous one, skip this element/output.



You can begin the YAML output now:



"""





\# few-shot prompt



prompt:

"""

You are a security requirements extractor.



Extract key data elements (KDEs) and their associated

security requirements from the Docker CIS Benchmark

document below.



A KDE is an object, resource, file, component, or

configuration governed by security requirements.



Read the recommendation titles and their supporting

content to identify KDEs and security requirements.



Example 1:



Input:



3.15 Ensure that the Docker socket file ownership

is set to root:docker.



Description:

The Docker socket file should be owned by root

and the docker group.



3.16 Ensure that the Docker socket file permissions

are set to 660 or more restrictively.



Description:

Restrict access to the Docker socket file.



Output:



element1:

&#x20; name: "Docker socket file"

&#x20; requirements:

&#x20;   - "3.15 Set the Docker socket file ownership to root:docker."

&#x20;   - "3.16 Set the Docker socket file permissions to 660 or more restrictively."



Example 2:



Input:



4.9 Ensure that COPY is used instead of ADD

in Dockerfiles.



Description:

Use COPY to copy local files into container images.



4.10 Ensure secrets are not stored in Dockerfiles.



Description:

Sensitive information should not be embedded

in Dockerfiles.



Output:



element1:

&#x20; name: "Dockerfile instructions"

&#x20; requirements:

&#x20;   - "4.9 Use COPY instead of ADD in Dockerfiles."

element2:

&#x20; name: "Dockerfile secrets"

&#x20; requirements:

&#x20;   - "4.10 Do not store secrets in Dockerfiles."



Now perform the same task on the document below.



Group requirements related to the same KDE.

Use short and consistent KDE names.

Preserve the original meaning and recommendation numbers.



Ignore references and CIS Controls mappings.

Do not copy the examples unless their requirements

also appear in the document.

Do not invent information.



Return only a valid YAML dictionary.

Do not include explanations or Markdown.

Do not include explanations or Markdown.

If an element/output is exactly the same as the previous one, skip this element/output.



DOCUMENT TEXT BEGIN HERE:



"""



suffix: 

"""



END DOCUMENT HERE



The document above is the complete input for this task.



Extract its KDEs and associated security requirements.

Group requirements related to the same KDE.



Return only the YAML dictionary.

Do not continue writing the document.

Do not ask for more input.

Do not include explanations or Markdown.

If an element/output is exactly the same as the previous one, skip this element/output.



You can begin the YAML output now:



"""







\## chain-of-thought prompt 





prompt:

"""

You are a security requirements extractor.



Identify key data elements (KDEs) and their associated

security requirements in the Docker CIS Benchmark

document below.



A KDE is an object, resource, file, component, or

configuration governed by security requirements.



Analyze the document step by step.



Step 1:

Identify each Docker Benchmark recommendation.

Read its title, description, rationale, and remediation.



Step 2:

Determine what object, resource, file, component,

or configuration the recommendation is protecting

or controlling. This is the KDE.



Step 3:

Identify the security requirement associated with

that KDE. Preserve its original meaning and number.



Step 4:

Group all requirements related to the same KDE.

Use consistent KDE names and remove duplicates.



Step 5:

Check that every extracted requirement is supported

by the document. Organize the results into YAML.



Ignore page numbers, references, and CIS Controls mappings.

Do not invent requirements or recommendation numbers.



Use the following YAML structure:

\- element1, element2, and so on as dictionary keys.

\- name: the KDE name.

\- requirements: a list of quoted security requirements.



Return only the final YAML.

Do not output the intermediate reasoning.

Do not include explanations or Markdown.

If an element/output is exactly the same as the previous one, skip this element/output.



DOCUMENT TEXT BEGIN HERE:



"""



suffix: 

"""



END DOCUMENT HERE



The document above is the complete input for this task.



Extract its KDEs and associated security requirements.

Group requirements related to the same KDE.



Return only the YAML dictionary.

Do not continue writing the document.

Do not ask for more input.

Do not include explanations or Markdown.

If an element/output is exactly the same as the previous one, skip this element/output.



You can begin the YAML output now:



"""





