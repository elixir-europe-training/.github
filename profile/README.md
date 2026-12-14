# Welcome to the ELIXIR-Europe Training GitHub

The ELIXIR Europe Training GitHub Organisation is the main GitHub space for the ELIXIR Training Platform. It provides a centralised location for hosting and sharing training resources developed by the ELIXIR community.  

#### Which Training Resources Can Be Hosted?
A training resource should meet the following criteria to be eligible for hosting in the ELIXIR Europe Training GitHub Organisation:
- Relevance: The proposed resource must have a clear connection to training, education, the ELIXIR Training Platform or training infrastructure within ELIXIR.
- ELIXIR connection: The resource should be developed by, or have a clear association with, an ELIXIR entity, initiative, project or collaboration.
- The proposed repository does not duplicate an existing resource. If a repository with the same or a similar name already exists, the Organisation Owners should consider whether the existing resource could be improved through collaboration with the requester.

**Examples** of training resources that may be hosted in the ELIXIR Europe Training GitHub Organisation include:
- ELIXIR Lessons[^1] or training materials that were developed with ELIXIR funding.
- ELIXIR Training handbooks and guides[^2].
- ELIXIR Training-related tools and resources.
- Other training-related or educational resources that support the activities and objectives of the ELIXIR Training Platform.

### Roles and Responsibilities
Access to the GitHub organisation and its repositories should follow the principle of least privilege (PoLP)[^3], ensuring that individuals have the permissions necessary to undertake their responsibilities without granting unnecessary administrative access.

#### Organisation Owners
<details> 
Organisation Owners are responsible for the overall management and governance of the GitHub organisation. Organisation Owners shall include staff from ELIXIR Europe Hub and can comprise additional members of the ELIXIR Training Platform Executive Committee (ExCo). At least two individuals should hold the GitHub Owner role at all times to ensure continuity. Organisation owners will be assigned the **Owner role** in the GitHub organisation.

Their responsibilities include:
- Review requests for new repositories in the ELIXIR Europe Training GitHub Organisation.
- Decide whether proposed resources are eligible to be hosted in the organisation.
- Create repositories once requests have been approved.
- Manage access permissions.
- Assign repository permissions to Repository Leads.
- Ensure that each repository has at least two leads.
- Support repository leads with GitHub-related administrative matters.
- Manage organisation-level settings and security.
- Conduct periodic reviews of the organisation and its repositories.
- Archive repositories when appropriate, following consultation with their maintainers.

</details>

#### Repository leads
<details>
Repository leads are responsible for the ongoing management and maintenance of their respective repositories. They should normally be individuals leading the development of the training resource, or individuals who have agreed to take responsibility for its continued maintenance. Repository Leads are expected to have sufficient GitHub knowledge to manage their repositories independently. At least two individuals should hold the Repository Lead role for a repository at all times to ensure continuity.

Their responsibilities include:
- Maintain the repository and its documentation.
- Review and manage contributions, issues and pull requests.
- Ensure that appropriate licensing and attribution information is included (refer to <https://github.com/elixir-europe> guidance for more information).
- Identify additional Repository Leads where necessary.
- Inform the Organisation Owners if they are no longer able to maintain the repository, and nominate a new Repository Lead that agreed to take on the role.
- Carry out periodic reviews to ensure that the repository is up to date.
- Ensure that the repository remains accessible and usable for its intended audience.
</details>

### Requesting a New Repository
Individuals or groups wishing to create a repository within the ELIXIR Europe Training GitHub Organisation should contact the Organisation Owners in the first instance.

#### Repository Conventions
The following conventions should be used to ensure consistency and make repositories accessible and interoperable.
- **Naming:** Select an informative name alongside a concise summary of the repository. Assign [GitHub topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) to categorise the respective ELIXIR initiative, domain, and associated technologies. Examples of naming are shown in the section below.
- **Contributions**: Where possible, resources should be designed to support contributions from and participation by other members of the ELIXIR community.
- **Documentation**: The repository must include a README file and follow GitHub’s recommendations for README files[^4].
- **Licensing**: Wherever possible, an appropriate open licence should be included so that resources can be shared and reused in accordance with its terms (refer to <https://github.com/elixir-europe> for more information).
- **Responsibilities**: Include a CODEOWNERS file[^5] to identify the Repository Leads.

#### Repository naming guidelines
For Training Platform resources: `ELIXIR-TrP-<Name-of-Lesson-or-Project>`, e.g. `ELIXIR-TrP-FAIR-training-handbook`.  
For resources associated with another ELIXIR entity: `ELIXIR-<Entity-Abbreviation>-<Name-of-Lesson-or-Project>`, e.g `ELIXIR-SCO-spatial-omics-2026`. SCO is the abbreviation for the ELIXIR Single Cell Omics Community.

These prefixes should be retained to indicate the resource’s association and promote a sense of ownership. As good practice, repository names should:
- Be descriptive and concise.
- Use the agreed prefix.
- Avoid unnecessary abbreviations.
- Use hyphens to separate words.
- Avoid spaces and special characters.
- Be consistent with existing repositories.

### Repository Sustainability
The sustainability of the ELIXIR Europe Training GitHub Organisation depends on shared responsibility between the organisation owners, the repository leads and contributors of the respective repositories.

#### Managing inactive repositories
If a repository appears to be inactive or no longer maintained.
1.  The Organisation Owners should contact the Repository Leads to confirm the status of the resource.
2.  If the Repository Leads confirm that they can no longer maintain the repository, they should be given the opportunity to nominate new Repository Leads. If no new Leads can be identified, the repository may be archived.
3.  If the training resource is no longer maintained, or the Repository Leads do not respond after reasonable attempts to contact them, the repository may be considered for archiving.
4.  The decision should take into account the resource’s continued relevance and potential value to the ELIXIR community.

#### Archiving repositories
Repositories that are obsolete, duplicated or no longer maintained may be archived. Archiving should be preferred over deletion, as it preserves the repository and its history while making clear that it is no longer actively maintained.
The archiving policy of this SOP is in line with the [ELIXIR Europe GitHub](https://github.com/elixir-europe).

[^1]: The use of the [ELIXIR Lesson Template](https://training-splash.org/elixir-lesson-template) should be encouraged when developing ELIXIR Lessons for consistency.
[^2]: The use of the [ELIXIR Toolkit Theme](https://elixir-belgium.github.io/elixir-toolkit-theme/) should be encouraged when developing ELIXIR training-related guides or documentation.
[^3]: <https://en.wikipedia.org/wiki/Principle_of_least_privilege>
[^4]: [GitHub README file best practice](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)
[^5]: [CODEOWNERS file best practice](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

