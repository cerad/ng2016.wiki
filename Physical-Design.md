These are resources shared across multiple projects which, for the most part, seldom change.

    PhysicalVenue
    PhysicalLocation - individual fields
    PhysicalPerson - referee, coach, player etc
    PhysicalTeam - Varsity Boys Sparkman High School

    PhysicalLevel - High School Varsity Girls, AYSO Select U19B, USSF U15G Div I

    PhysicalOrganization - Regions, clubs, schools etc

For 2016 I dropped the PhysicalPerson and only used RegisteredPerson.  Works well but want to go back to using both.  Got messy in 2014 but mainly due to poor design.

We also need things like current certifications and current registration for people.  Certified as a referee in ayso or in a state.  Yearly volunteer form.  Yearly training requirements. Etc.

    PhysicalPersonCertification
    PhysicalPersonRegistration
    PhysicalPersonBackgroundChecks

Note that all the person information does end up being copied to the RegisteredPerson entity so no casual access is required.  Do want a way to feedback.