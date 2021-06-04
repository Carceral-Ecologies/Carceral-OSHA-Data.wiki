**Establishment** - "The term establishment means a single physical location where business is conducted or where services or operations are performed. Where distinctly separate activities are performed at a single physical location, each activity shall be treated as a separate establishment. Typically, an establishment as used in this part refers to a field activity, regional office, area office, installation, or facility." [Link](https://www.osha.gov/laws-regs/regulations/standardnumber/1960/1960.2)

# OSHA's Data Dictionary 
**OSHA Data Dictionary** - [Source Link](https://enforcedata.dol.gov/views/dd_display.php)

**OSHA Inspection Detail Definitions** - [Source Link](https://www.osha.gov/data/inspection-detail-definitions)

# The Toxicity Variables
* **Initial_penalty** - Initial penalty assigned by OSHA for the citations.
* **Current_penalty** - The penalty the facility was assigned for the citation. It is important to examine if this field is empty for a specific citation as it may indicate that the OSHA investigation has not been finalized. You can check the case close and case contest dates to gain an idea of the citations status.
* **FTA_penalty - Failure to Abate Penalty** - [Source Link](https://www.osha.gov/sites/default/files/enforcement/directives/CPL_02-00-160.pdf) - "A failure to abate exists when a previously cited violation continues unabated and the abatement date has passed or the abatement date is covered under a settlement agreement, or the employer has not complied with interim measures within the allotted time specified in a long-term abatement plan."
* **Hazsub1-5** - The OSHA data provide space to identify up to five hazardous substances per citation. Our analysis showed most of this data to be missing and that hazsub4 and hazsub5 contained no information. [OSHA uses the EPA guidelines to identify hazardous substances](https://www.osha.gov/laws-regs/standardinterpretations/1996-11-07). [This searchable database](https://www.osha.gov/chemicaldata/index.html) can be used to identify what the hazsub codes stand for.
* **Gravity** - [Source Link](https://www.osha.gov/sites/default/files/enforcement/directives/CPL_02-00-160.pdf) - " The gravity of the violation is the primary consideration in determining penalty
amounts. It shall be the basis for calculating the basic penalty for serious and other-than serious violations. To determine the gravity of a violation, the following two assessments shall be made: The severity of the injury or illness which could result from the alleged violation. The probability that an injury or illness could occur as a result of the alleged violation." According to OSHA documentation the gravity variable is a categorical variable with  three levels; however, our examination of the data identified a fourth level. According to OSHA: 1 - Low Gravity; 3 - ????; 5 - Moderate Gravity; 10 - High Gravity 
* **Nr_instances** - Describes the number of times the specific violation was identified by OSHA.
* **Nr_exposed** - Number of employees exposed.
* **Rec** - Describes the reason for the inspection.
* * A = [Accident](https://www.dir.ca.gov/dosh/Enforcementpage.htm) - "Reports of accidents resulting in serious injury or illness or death."
* * C = [Complaint](https://www.dir.ca.gov/dosh/Enforcementpage.htm)  - "Complaints of workplace hazards filed by employees, employee representatives, and others. Reports of serious violations received from law enforcement."
* * I = [Imminent Danger](https://www.osha.gov/as/opa/worker/danger.html) - "... any conditions or practices in any place of employment which are such that a danger exists which could reasonably be expected to cause death or serious physical harm immediately or before the imminence of such danger can be eliminated through the enforcement procedures otherwise provided by this Act."
* * R = [Referral](https://www.dir.ca.gov/DOSHPol/P&PC-90.pdf) - "A referral to the Division of Occupational Safety and Health is distinguished from a complaint to the Division solely by the source providing the information about the potentially hazardous workplace condition Information about a potentially hazardous workplace condition originating from a non-governmental organizational entity, like print or electronic news organizations, shall be categorized as a referral. There are also referrals from within Cal/OSHA." 
* * V = [Variance](https://www.osha.gov/variance-program) - Related to the OSHA Variance Program. 
* **Standard** - Provides the legal safety or health standard cited by OSHA.
* **Viol_type - Violation Type** - [Source Link](https://www.osha.gov/publications/fedrites)
* * **Other than serious** - " “A violation that has a direct relationship to job safety and health, but is not serious in nature, is classified as "other-than-serious."
* * **Serious** - “A serious violation exists when the workplace hazard could cause an accident or illness that would most likely result in death or serious physical harm, unless the employer did not know or could not have known of the violation.”
* * **Willful** - “A willful violation is defined as a violation in which the employer either knowingly failed to comply with a legal requirement (purposeful disregard) or acted with plain indifference to employee safety.”
* * **Repeated ** - “A Federal agency may be cited for a repeated violation if the agency has been cited previously for the same or a substantially similar condition and, for a serious violation, OSHA's regionwide (see last page) inspection history for the agency lists a previous OSHA Notice issued within the past five years; or, for an other-than-serious violation, the establishment being inspected received a previous OSHA Notice issued within the past five years.”



