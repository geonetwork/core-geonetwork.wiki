The GeoNetwork Project Steering Committee (PSC) makes decisions on GeoNetwork opensource project issues. The PSC consists of a maximum of seven experienced and active members of the community. 

In brief the committee votes on proposals on the [roadmap](https://github.com/orgs/geonetwork/projects/2). Proposals are available for review for at least two days, and a single veto (-1) is sufficient to delay progress though ultimately a majority of members can pass a proposal.

 * [[GeoNetwork Change Proposals]]
 * [Committer Responsibility Guidelines](Committer-Guideline)

Members that are inactive can be replaced by the PSC. If the PSC becomes dysfunctional, the project management falls back to the chair. 

## Members of the Project Steering Committee

 * Jeroen Ticheler (jeroen ticheler * geocat net) [GeoCat](https://www.geocat.net) - Chair
 * Francois Prunayre [Titellus](https://titellus.net)
 * Simon Pigot [CSIRO](https://www.csiro.au)
 * Florent Gravin [CamptoCamp](https://camptocamp.com)
 * Jose Garcia [GeoCat](https://www.geocat.net)
 * Paul van Genuchten [ISRIC](https://www.isric.org)

## Former members of the PSC

 * Jo Cook
 * Patrizia Monteduro (Patrizia Monteduro * fao org) [FAO-UN](https://www.fao.org)
 * Emanuele Tajariol (e tajariol * gmail com) [GeoSolutions](https://www.geosolutionsgroup.com)
 * Jesse Eichar
 * Andrea Carboni (acarboni * crisalis-tech com - Independent consultant)
 * Archie Warnock (warnock * awcubed com) [A/WWW Enterprises](https://www.awcubed.com)

## Detailed Process

 1. Proposals are written up and submitted on the [https://lists.sourceforge.net/mailman/listinfo/geonetwork-devel geonetwork-dev] mailing list for discussion and voting, by any interested party, not just committee members.
 2. Proposals need to be available for review for at least two business days before a final decision can be made. 
 3. Respondents may vote "+1" to indicate support for the proposal and a willingness to support implementation. 
 4. Respondents may vote "-1" to veto a proposal, but must provide clear reasoning and alternate approaches to resolving the problem within the two days.
 5. A vote of -0 indicates mild disagreement, but has no effect.  A 0 indicates no opinion.  A +0 indicates mild support, but has no effect. 
 6. Anyone may comment on proposals on the list, but only members of the Project Steering Committee's votes will be counted. 
 7. A proposal will be accepted if it receives +2 (including the proposer) and no vetoes (-1). 
 8. If a proposal is vetoed, and it cannot be revised to satisfy all parties, then it can be resubmitted for an override vote in which a majority of all eligible voters indicating +1 is sufficient to pass it.  Note that this is a majority of all committee members, not just those who actively vote. 
 9. Upon completion of discussion and voting the proposer should announce whether they are proceeding (proposal accepted) or are withdrawing their proposal (vetoed). 
 10. The Chair gets a vote.
 11. The Chair is responsible for keeping track of who is a member of the Project Steering Committee. 
 12. Addition and removal of members from the committee, as well as selection of a Chair should be handled as a proposal to the committee. The selection of a new Chair also requires approval of the OSGeo board. 
 13. The Chair adjudicates in cases of disputes about voting.

## Detailed Process: Update

 1. Proposals are written up and submitted on the project [roadmap](https://github.com/orgs/geonetwork/projects/2) board for discussion and voting, by any interested party, not just committee members.

    ![image](https://github.com/user-attachments/assets/6da90514-0acc-4b6a-bb76-7696813e1047)

 2. The project board lists opportunity or challenge under consideration by project leadership. This is also used to share sponsorship opportunities for transparency with stakeholders and OSGeo.

 3. Proposals are shared for review when ready, and should include a heading to record votes:

    ```markdown
    ## Support 

    PSC support:

    * Emanuele Tajariol:
    * Florent Gravin:
    * Francois Prunayre:
    * Jeroen Ticheler:
    * Jose Garcia:
    * Paul van Genuchten:
    * Simon Pigot:

    Community support:

    * non-voting member feedback here

    Core contributors:

    * Acknowledgements of sponsor, service provider, or customer funding this activity
    ``` 

 2. Proposed: Anyone may comment on proposal, but only members of the Project Steering Committee's votes will be counted. 
     
    * Respondents may vote "+1" to indicate support for the proposal and a willingness to support implementation. 
    * Respondents may vote "-1" to veto a proposal, but must provide clear reasoning and alternate approaches to resolving the problem within the two days.
    * A vote of -0 indicates mild disagreement, but has no effect.  A 0 indicates no opinion.  A +0 indicates mild support, but has no effect. 
    
    Proposals need to be available for review for at least two business days before a final decision can be made. 

 3. Accepted: A proposal will be accepted if it receives +2 (including the proposer) and no vetoes (-1).
    
 5. Vetoed: If a proposal is vetoed, 
    
    * It can be revised to satisfy all parties and accepted.
    * If it cannot be revised to satisfy all parties, then it can be resubmitted for an **override** vote in which a majority of all eligible voters indicating +1 is sufficient to pass it.

      Note that this is a majority of all committee members, not just those who actively vote. 

 4. Done: Accepted proposals often turn into an issue or pull-request in GitHub, and can be marked done when complete.

 5. Withdrawn: Upon completion of discussion and voting the proposer should announce whether they are proceeding (proposal accepted) or are withdrawing their proposal.

 6. The role of the Chair:
    
    * The Chair gets a vote.
    * The Chair is responsible for keeping track of who is a member of the Project Steering Committee. 
    * The Chair adjudicates in cases of disputes about voting.

 7. Addition and removal of members from the committee, as well as selection of a Chair should be handled as a proposal to the committee. The selection of a new Chair also requires approval of the OSGeo board. 

## When is Vote Required?

 * Anything that could cause backward compatibility issues. 
 * Adding substantial amounts of new code. 
 * Changing inter-subsystem APIs, or objects. 
 * Issues of procedure.
 * When releases should take place.
 * Anything that might be controversial. 
 * Add a new member to the PSC
 * Add a new committer to the code repository

## Observations

 * The Chair is the ultimate adjudicator if things break down.
 * The absolute majority rule can be used to override an obstructionist veto, but it is intended that in normal circumstances vetoers need to be convinced to withdraw their veto. We are trying to reach consensus. 

See also the [Authors document](https://github.com/geonetwork/core-geonetwork/blob/main/docs/manual/docs/overview/authors.md#members-of-the-project-steering-committee) in the documentation