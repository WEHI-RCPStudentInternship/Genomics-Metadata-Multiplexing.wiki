# Comprehensive Test Guide for Genomics Metadata Multiplexing (GMM) & CELSeq Projects

This document serves as a unified guide for testing the Genomics Metadata Multiplexing (GMM) and CELSeq projects, ensuring a smooth transition to the WEHI Milton Cloud. Designed for clarity and accessibility, it encompasses both application functionality tests and the broader test infrastructure, catering to both technical and non-technical users.

## Key Testing Objectives and Scopes

The testing framework is structured around several key objectives, each with its defined scope, to ensure thorough validation of the projects post-migration.

### Objectives and Scopes

| Aspect        | Objectives                                                                                                                      | Scope                                                                                                                                                     |
|---------------|---------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Functional**    | Ensure core functionalities and performance are maintained post-migration.   | Verification of Shiny/R version of Marek's code and integration with student work.                                                     |
| **Compatibility** | Validate data accuracy and processing efficiency with existing workflows.                       | Assessment of data processing precision and accuracy, especially with FlowJO processing.                                                                  |
| **Automation**    | Facilitate continuous integration and delivery through automated testing processes.                                                    |                                                                                                                                                           |
| **Performance**   | Evaluate processing time and resource utilization efficiency.                                                                 |                                                                               |
| **Usability**     | Ensure ease of use and accessibility of both projects.                                                                 | Emphasis on automated processes for continuous validation covering functional, performance, usability, and compatibility aspects. |

### Test Data and Flow

Test data, including FCS files, Index Primer, and template files, are available in the [sample_data directory](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/main/sample_data). The test flow involves preparing and processing representative FCS files and corresponding plate designs, utilizing both Marek's Code and Student Work outputs.

### Test Environment Setup

A Shiny/R server environment that mirrors the WEHI Milton Cloud deployment environment is configured, equipped with the latest version of FlowJo for FCS file pre-processing.

## Application Functionality Tests

For detailed application functionality tests, including input files for Marek's Code and Student's Code, expected output files, and MD5 hash values for output file verification, please visit: [Application Functionality Test Details](https://github.com/WEHI-ResearchComputing/Genomics-Metadata-Multiplexing/tree/shiny-r-dev/test).

## Test Execution and Validation

A GitHub Actions workflow automates the deployment and testing of the Shiny/R application, ensuring continuous validation with every code commit.

### Test Categories

| Category               | Objective                                                                 | Method                                                                                                                                                               |
|------------------------|---------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Functional Verification**| Retain all intended functionalities post-migration. | Functionality comparison against a requirements checklist.                                                       |
| **Precision and Accuracy** | Match processing results with expected outcomes. | SHA256 checksum comparison for output file integrity and accuracy. Extract and compare critical fields for precision. |
| **Efficiency Evaluation**  | Meet/exceed efficiency benchmarks. | Time processing and compare resource usage to historical data.                                  |

## Consistency Across Operations

Each operation within the testing framework is designed to produce consistent results, ensuring reliability and accuracy:

- Operations should yield identical outcomes, confirmed by comparing MD5 hash values of the output files.
- A streamlined operation that merges with or without the Primer Index file (Operations 3 and 4) should return the same results, validated through MD5 checksums.

## Result Comparison and Marginal Error Handling

A comparison script calculates SHA256 checksums for output file integrity and accuracy. Fields requiring specific scrutiny are extracted and compared against predefined margins based on lab standards.

## Continuous Integration and Delivery

The CI/CD pipeline incorporates testing scripts within GitHub Actions, ensuring the automatic test suite runs against the latest codebase with notifications for any discrepancies.

