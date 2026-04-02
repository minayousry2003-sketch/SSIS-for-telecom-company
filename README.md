## How It Works
1. **Extract**: SSIS packages read telecom call detail records (CDRs) from CSV files.
2. **Transform**:
   - Derived columns calculate call duration and cost.
   - Data conversion aligns IMSI, LAC, and Cell IDs with SQL schema.
   - Conditional splits redirect malformed records.
3. **Load**: Cleaned data is loaded into SQL Server tables for analysis.
4. **Error Handling**: Invalid rows are redirected to an error log table.
