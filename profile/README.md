# Welcome to the ELIXIR-Europe Training GitHub Space

The ELIXIR Europe Training GitHub Organisation is the main GitHub space for the ELIXIR Training Platform. It provides a centralised location for hosting and sharing training resources developed by the ELIXIR community.  Below is the Standard Operating Procedure that sets out the governance arrangements, operational processes and responsibilities for managing the ELIXIR Europe Training GitHub Organisation

## Standard Operating Procedure (SOP) for the Management and Maintenance of the ELIXIR Europe Training GitHub Organisation
**Document Details:**

- **SOP title:** Management and Maintenance of the ELIXIR Europe Training GitHub Organisation.

- **Version:** 1.0

- **Release date:** November 2026

- **Authors:** Alexia Cardona, Geert van Geest, Mihail Anton

- **Contributors:** Alexander Botzki, Oliver Sand

### 1. Purpose
This Standard Operating Procedure (SOP) sets out the governance arrangements, operational processes and responsibilities for managing the ELIXIR Europe Training GitHub Organisation. Its aim is to provide an organised and consistent approach to hosting, managing and maintaining training resources developed across ELIXIR Europe.

The SOP aims to:

- Provide clear guidance on the types of training resources that can be hosted within the ELIXIR Training GitHub Organisation.

- Define the roles and responsibilities of the Organisation Owners and Repository Leads.

- Establish a consistent process for requesting and creating new repositories.

- Define repository naming conventions.

- Promote good practices in the organisation and maintenance of training resources.

- Support the long-term sustainability of the GitHub organisation through shared responsibilities and periodic reviews.

### 2. Scope
This SOP applies to the management of the ELIXIR Europe Training GitHub Organisation: <https://github.com/elixir-europe-training>. It is aligned with the overall ELIXIR GitHub repository recommendations: <https://github.com/elixir-europe#elixir-github-repository-recommendations>.

The ELIXIR Europe Training GitHub Organisation is the main GitHub space for the ELIXIR Training Platform. It provides a centralised location for hosting and sharing training resources developed by the ELIXIR community.

#### 2.1 Eligibility Criteria: Which Training Resources Can Be Hosted?
A training resource should meet the following criteria to be eligible for hosting in the ELIXIR Europe Training GitHub Organisation:

- Relevance: The proposed resource must have a clear connection to training, education, the ELIXIR Training Platform or training infrastructure within ELIXIR.

- ELIXIR connection: The resource should be developed by, or have a clear association with, an ELIXIR entity, initiative, project or collaboration.

- The proposed repository does not duplicate an existing resource. If a repository with the same or a similar name already exists, the Organisation Owners should consider whether the existing resource could be improved through collaboration with the requester.

#### 2.2 Examples of Training Resources that can be hosted
Examples of training resources that may be hosted in the ELIXIR Europe Training GitHub Organisation include:

- ELIXIR Lessons[^1] or training materials that were developed with ELIXIR funding.

- ELIXIR Training handbooks and guides[^2].

- ELIXIR Training-related tools and resources.

- Other training-related or educational resources that support the activities and objectives of the ELIXIR Training Platform.

### 3. Roles and Responsibilities
This section describes the different roles and responsibilities required to ensure the effective and sustainable management of the ELIXIR Europe Training GitHub Organisation.

Access to the GitHub organisation and its repositories should follow the principle of least privilege (PoLP)[^3], ensuring that individuals have the permissions necessary to undertake their responsibilities without granting unnecessary administrative access.

#### 3.1 Organisation Owners
Organisation Owners are responsible for the overall management and governance of the GitHub organisation. Organisation Owners shall include staff from ELIXIR Europe Hub and can comprise additional members of the ELIXIR Training Platform Executive Committee (ExCo). At least two individuals should hold the GitHub Owner role at all times to ensure continuity.

Their responsibilities include:

- Review requests for new repositories in the ELIXIR Europe Training GitHub Organisation (see section 4).

- Decide whether proposed resources are eligible to be hosted in the organisation.

- Create repositories once requests have been approved.

- Manage access permissions.

- Assign repository permissions to Repository Leads.

- Ensure that each repository has at least two leads.

- Support repository leads with GitHub-related administrative matters.

- Manage organisation-level settings and security.

- Conduct periodic reviews of the organisation and its repositories.

- Archive repositories when appropriate, following consultation with their maintainers (see section 6).

Organisation Owners will be assigned the **Owner role** in the GitHub organisation.

#### 3.2 Repository Leads
Repository Leads are responsible for the ongoing management and maintenance of their respective repositories. They should normally be individuals leading the development of the training resource, or individuals who have agreed to take responsibility for its continued maintenance. Repository Leads are expected to have sufficient GitHub knowledge to manage their repositories independently. At least two individuals should hold the Repository Lead role for a repository at all times to ensure continuity.

Their responsibilities include:

- Maintain the repository and its documentation.

- Review and manage contributions, issues and pull requests.

- Ensure that appropriate licensing and attribution information is included (refer to <https://github.com/elixir-europe> guidance for more information).

- Identify additional Repository Leads where necessary.

- Inform the Organisation Owners if they are no longer able to maintain the repository, and nominate a new Repository Lead that agreed to take on the role.

- Carry out periodic reviews to ensure that the repository is up to date.

- Ensure that the repository remains accessible and usable for its intended audience.

### 4. Requesting a New Repository
All requests for new repositories in the ELIXIR Europe Training GitHub Organisation should follow a standard process to ensure consistency and maintain the quality for the GitHub organisation.

#### 4.1 Submitting a request
Individuals or groups wishing to create a repository within the ELIXIR Europe Training GitHub Organisation should contact the Organisation Owners in the first instance.

### 5. Repository Conventions
The following conventions should be used to ensure consistency and make repositories accessible and interoperable.

- **Naming:** Select an informative name alongside a concise summary of the repository. Assign [GitHub topics](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/classifying-your-repository-with-topics) to categorise the respective ELIXIR initiative, domain, and associated technologies. Examples of naming are shown in the section below.

- **Contributions**: Where possible, resources should be designed to support contributions from and participation by other members of the ELIXIR community.

- **Documentation**: The repository must include a README file and follow GitHub’s recommendations for README files[^4].

- **Licensing**: Wherever possible, an appropriate open licence should be included so that resources can be shared and reused in accordance with its terms (refer to <https://github.com/elixir-europe> for more information).

- **Responsibilities**: Include a CODEOWNERS file[^5] to identify the Repository Leads.

#### 5.1 Repository naming guidelines
**For Training Platform resources:**

`ELIXIR-TrP-<Name-of-Lesson-or-Project>`

For example:

- `ELIXIR-TrP-FAIR-training-handbook`

**For resources associated with another ELIXIR entity:**

`ELIXIR-<Entity-Abbreviation>-<Name-of-Lesson-or-Project>`

For example:

- `ELIXIR-SCO-spatial-omics-2026`

SCO is the abbreviation for the ELIXIR Single Cell Omics Community.

These prefixes should be retained to indicate the resource’s association and promote a sense of ownership. As good practice, repository names should:

- Be descriptive and concise.

- Use the agreed prefix.

- Avoid unnecessary abbreviations.

- Use hyphens to separate words.

- Avoid spaces and special characters.

- Be consistent with existing repositories.

### 6. Repository Sustainability
The sustainability of the ELIXIR Europe Training GitHub Organisation depends on shared responsibility between the Organisation Owners, the Repository Leads and contributors of the respective repositories.

As no dedicated budget is allocated to the ongoing maintenance of the organisation, the management approach should minimise central administrative requirements while ensuring that repositories remain useful and accessible. ELIXIR Communities, Platforms, Focus Groups and Working Groups should be encouraged to take ownership of their training resources and nominate Repository Leads.

#### 6.1 Managing inactive repositories
If a repository appears to be inactive or no longer maintained:

1.  The Organisation Owners should contact the Repository Leads to confirm the status of the resource.

2.  If the Repository Leads confirm that they can no longer maintain the repository, they should be given the opportunity to nominate new Repository Leads. If no new Leads can be identified, the repository may be archived.

3.  If the training resource is no longer maintained, or the Repository Leads do not respond after reasonable attempts to contact them, the repository may be considered for archiving.

4.  The decision should take into account the resource’s continued relevance and potential value to the ELIXIR community.

#### 6.2 Archiving repositories
Repositories that are obsolete, duplicated or no longer maintained may be archived. Archiving should be preferred over deletion, as it preserves the repository and its history while making clear that it is no longer actively maintained.

The archiving policy of this SOP is in line with the ELIXIR-Europe GitHub SOP, which states that a repository may be proposed for archival when all three of these indicators apply:

1.  it has no licence file;

2.  it has had no commits to its main branch in the past two years, with discretion to extend this to three years; and

3.  it has no repository-level administrators beyond the organisation’s default administrators.

### 7. Review and Updating of this SOP
This SOP should be reviewed periodically by the Organisation Owners, in consultation with the ELIXIR Training Platform, and updated as necessary. The SOP should remain publicly accessible through the ELIXIR Europe Training GitHub Organisation.

### Reference
ELIXIR Europe GitHub SOP: <https://github.com/elixir-europe>

[^1]: The use of the [ELIXIR Lesson Template](https://training-splash.org/elixir-lesson-template) should be encouraged when developing ELIXIR Lessons for consistency.

[^2]: The use of the [ELIXIR Toolkit Theme](https://elixir-belgium.github.io/elixir-toolkit-theme/) should be encouraged when developing ELIXIR training-related guides or documentation.

[^3]: <https://en.wikipedia.org/wiki/Principle_of_least_privilege>

[^4]: [GitHub README file best practice](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-readmes)

[^5]: [CODEOWNERS file best practice](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)

