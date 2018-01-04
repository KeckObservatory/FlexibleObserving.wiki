# Flexiblee Observing
## Database schema for redesign
## Database select use cases

**Telescope schedule**
   * Return a single row for Keck # and yyyy-mm-dd, row should include all information displayed on the telescope schedule webpage
   * Ability to query each individual element: PI, Observers, Instruments, Projects, Accounts, SA, OA, NA... 
   * No complicated strings that need to be parsed (slash, parenthesis...)

**Instrument configuration**

**Night staff**
   * Return all night staff for yyyy-mm-dd
   * Return all night staff for Keck # and yyyy-mm-dd
   * Who is the EEoc/NA/OA/SA/SWoc for Keck N and yyyy-mm-dd
   * Return contact information for employee alias
## Database insert/update use cases

**Telescope schedule**