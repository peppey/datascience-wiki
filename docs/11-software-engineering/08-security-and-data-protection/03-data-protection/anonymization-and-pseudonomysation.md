# Anonymization and Pseudonymization

Anonymization and pseudonymization are techniques for reducing privacy risks when processing personal data. They differ in whether individuals can still be identified.

## Anonymization

Anonymization is the process of transforming personal data so that individuals can no longer be identified, either directly or indirectly.

- Direct identifiers (e.g. names, email addresses) are removed.
- Indirect identifiers (e.g. age, location, occupation) may need to be generalized or removed.
- Re-identification must not be reasonably possible using available additional information.

Truly anonymized data is no longer considered personal data under the GDPR.

## Pseudonymization

Pseudonymization replaces identifying attributes with artificial identifiers (pseudonyms).

For example, a person's name may be replaced with a randomly generated ID. The mapping between the pseudonym and the original identity is stored separately.

- Reduces the risk of identifying individuals.
- Allows data to be linked across records.
- Re-identification remains possible using additional information.

Pseudonymized data is still considered personal data under the GDPR.

## Common Techniques

| Technique | Description |
|---|---|
| Data masking | Hides or replaces selected values. |
| Generalization | Reduces the precision of data (e.g. exact age to age groups). |
| Suppression | Removes identifying attributes. |
| Tokenization | Replaces sensitive values with generated tokens. |
| Data aggregation | Combines individual records into summarized statistics. |

**Key distinction:** Anonymization aims to make re-identification impossible, while pseudonymization separates identifying information from the remaining data. Pseudonymization is a safeguard, not a way to remove data from the scope of the GDPR.