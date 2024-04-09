## Test Scopes & Objectives

| Aspect        | Objectives                                                                                                                      | Scope                                                                                                                                                     |
|---------------|---------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Functional    | Ensure that the GMM and CELSeq projects retain core functionalities and performance post-migration to the WEHI Milton Cloud.   | Functional verification of the Shiny/R version of Marek's code and its integration with student work.                                                     |
| Compatibility | Validate compatibility with existing WEHI workflows, focusing on data accuracy and processing efficiency.                       | Precision and accuracy assessment in data processing, especially with FlowJO processing.                                                                  |
| Automation    | Automate testing processes to facilitate continuous integration and delivery.                                                    |                                                                                                                                                           |
| Performance   |                                                                                                                                  | Efficiency evaluation in terms of processing time and resource utilization.                                                                               |
| Usability     |                                                                                                                                  | Testing will cover functional, performance, usability, and compatibility aspects of both projects, with an emphasis on automated processes for continuous validation. |


### Test Data

Files relating to FCS, Index Primer, and other template files can be found within the [sample_data](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/sample_data) directory.

### Test Flow

<img width="1370" alt="image" src="https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/assets/62606765/9e5e3088-ec49-4e76-a212-87d40b41da1e">

| | | 
| ---- | ---- |
| **Marek's Code** | Identify and prepare representative FCS files and corresponding plate designs that were previously used with Marek's Flask app for testing. |
| **Student Work** | Utilise outputs from the student project as a baseline for expected results, ensuring these are processed with FlowJo to align with the chosen methodology. |
 
### Test Environment Setup

- Configure a Shiny/R server environment that closely mirrors the target deployment environment on WEHI Milton Cloud.
- Ensure the environment is equipped with the latest of FlowJo, necessary for pre-processing FCS files.

## Test Execution

Implement a GitHub Actions workflow: 
- Automates the deployment and testing of the Shiny/R application.
- Triggers tests on every commit to ensure continuous validation of changes.

| Category               | Objective                                                                 | Method                                                                                                                                                               |
|------------------------|---------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Functional Verification| Ensure the migrated app retains all intended functionalities post-migration, including file upload, processing, and result output generation. | Compare app functionalities against a checklist derived from the original and student projects' requirements.                                                       |
| Precision and Accuracy | Validate that the processing results of the integrated app match the expected outcomes derived from the baseline student results and meet the precision standards. | Use SHA256 checksums to compare the final output files. For critical fields where specific accuracy is needed, extract these fields and compare their values, allowing a marginal error as defined by the lab's acceptable thresholds. |
| Efficiency Evaluation  | Assess the app's processing time and resource usage to ensure it meets or exceeds the efficiency benchmarks established by the original Flask application. | Time the processing of test datasets and mirror resource usage, comparing these metrics to historical data from Marek's Flask app.                                  |

## Result Comparison And Marginal Error Handling

Implement a comparison script that calculates SHA256 checksums of the output files against the baseline checksums to ensure integrity and accuracy.

For fields requiring specific scrutiny, extract these values and use a predefined script to compare them, incorporating logic to handle marginal decimal precision errors. Define acceptable margins based on lab standards.

## GitHub Actions

Detail the CI/CD pipeline incorporating the testing scripts, ensuring that any push to the repository triggers the workflow, automatically running the test suite against the latest codebase.

Set up notifications for test outcomes to promptly address any failures or discrepancies.

## Miscellaneous

Maintain thorough documentation of the test plan, including test data sources, execution steps, expected outcomes, and marginal error thresholds. This documentation should be accessible to all team members and updated with any changes to testing strategies or objectives.
 