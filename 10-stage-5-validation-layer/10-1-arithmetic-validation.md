### 10.1 Arithmetic Validation

For every completed PAS-3 cluster:

```python
def validate_pas3_cluster(parent, children):

    allottee_list = get_child_by_type(children, "List-of-Allottees")

    # Allottee count reconciliation
    count_in_parent = parent.fields["number_of_allottees"].value
    count_in_list = allottee_list.extracted_fields["row_count"].value

    if count_in_parent != count_in_list:
        yield ValidationFlag(
            severity="HIGH",
            type="ALLOTTEE_COUNT_MISMATCH",
            message=f"PAS-3 states {count_in_parent} allottees. "
                    f"List of Allottees has {count_in_list} rows.",
            source_a=parent.fields["number_of_allottees"].source,
            source_b=allottee_list.fields["row_count"].source,
            recommended_action="Verify against original MCA filing"
        )

    # Consideration reconciliation
    total_in_parent = parent.fields["total_consideration"].value
    total_in_list = allottee_list.extracted_fields["sum_consideration"].value

    if abs(total_in_parent - total_in_list) > 1:  # ₹1 rounding tolerance
        yield ValidationFlag(
            severity="HIGH",
            type="CONSIDERATION_MISMATCH",
            message=f"PAS-3 states ₹{total_in_parent:,}. "
                    f"Sum from allottee list is ₹{total_in_list:,}. "
                    f"Difference: ₹{abs(total_in_parent - total_in_list):,}.",
            source_a=parent.fields["total_consideration"].source,
            source_b=allottee_list.fields["sum_consideration"].source,
            recommended_action="Check for allottees listed outside the main table"
        )
```

Every validation flag is a first-class object with severity, human-readable description, dual source attribution pointing to both conflicting values, and a specific recommended action. Not "there's a discrepancy" — but "page 3 of PAS-3 says ₹50,00,000 and the sum of column 4 in the allottee list is ₹49,99,500. Difference is ₹500. Check row 47."
