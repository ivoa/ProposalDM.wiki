# Using Gradle on the command line


Once the project has been checked out, it can be built and tested with the command `./gradlew test`. The first time that the command is run, it might take a while for all the external dependencies to be downloaded. However, subsequently the run-times should be much shorter
once these dependencies are cached locally.

The processing is carried out using a [gradle plugin](https://github.com/ivoa/vo-dml/blob/master/tools/ReadMe.md) - that offers several customised tasks for processing the VO-DML source to generate code and documentation - the `test` task described above will automatically run the code generation if necessary, as well as compiling the java and running the unit tests.

They typical output of a test looks as below - though note again if you change nothing then gradle will not carry out any unnecessary
steps on subsequent runs.

```
% ./gradlew test

> Task :vodmlGenerateJava
setting models
setting mapping
/Users/pharriso/Work/tmp/ProposalDM/binding_coords_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_ivoa_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_proposal_model.xml
opening file STC_coords-v1.0.vo-dml.xml
opening file IVOA-v1.0.vo-dml.xml
opening file proposaldm.vo-dml.xml
opening file proposalManagement.vo-dml.xml
Generating Java - considering models coords and ivoa and proposal and proposalManagement

-------------------------------------------------------------------------------------------------------
-- Generating Java code for model proposal [TBD].
-- last modification date of the model 2022-02-23T14:49:39Z
-------------------------------------------------------------------------------------------------------
    
Writing to Overall file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ProposalModel.java
package = org.ivoa.dm.proposal.prop
Writing package file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/package.html
Writing package info file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/package-info.java
Writing to jaxb index file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/jaxb.index
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ProposalKind.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/InvestigatorKind.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/InstrumentKind.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TextFormats.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/CalibrationTarget_intendedUse.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ObservingProposal.java base= haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/RelatedProposal.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Person.java base= haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Investigator.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Organization.java base= haschildren=true contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Observatory.java base=Organization haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Telescope.java base= haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TelescopeArrayMember.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TelescopeArray.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Instrument.java base= haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Backend.java base= haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ObservingConfiguration.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ObservingMode.java base= haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Justification.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/SupportingDocument.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Target.java base= haschildren=true contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/CelestialTarget.java base=Target haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/SolarSystemTarget.java base=Target haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Field.java base= haschildren=true contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TargetField.java base=Field haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Point.java base=Field haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Polygon.java base=Field haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Ellipse.java base=Field haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Constraint.java base= haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TimingConstraint.java base=Constraint haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TimingWindow.java base=Constraint TimingConstraint haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/SimultaneityConstraint.java base=Constraint TimingConstraint haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/PointingConstaint.java base=Constraint haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ScienceSpectralWindow.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/SpectralWindowSetup.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/ExpectedSpectralLine.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/PerformanceParameters.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/Observation.java base= haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TargetObservation.java base=Observation haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/CalibrationObservation.java base=Observation haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/prop/TechnicalGoal.java base= haschildren=false contained=false referredto=true
Opening file META-INF/persistence.xml
setting models
setting mapping
/Users/pharriso/Work/tmp/ProposalDM/binding_coords_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_ivoa_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_proposal_model.xml
opening file STC_coords-v1.0.vo-dml.xml
opening file IVOA-v1.0.vo-dml.xml
opening file proposaldm.vo-dml.xml
opening file proposalManagement.vo-dml.xml
Generating Java - considering models coords and ivoa and proposal and proposalManagement

-------------------------------------------------------------------------------------------------------
-- Generating Java code for model proposalManagement [TBD].
-- last modification date of the model 2022-02-23T14:49:39Z
-------------------------------------------------------------------------------------------------------
    
Writing to Overall file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/ProposalManagementModel.java
package = org.ivoa.dm.proposal.management
Writing package file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/package.html
Writing package info file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/package-info.java
Writing to jaxb index file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/jaxb.index
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/TacRole.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/OfferedCycles.java base= haschildren=false contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/ProposalCycle.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/Reviewer.java base= haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/CommitteeMember.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/TAC.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/SubmittedProposal.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/ReviewedProposal.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/AllocatedProposal.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/ProposalReview.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/ResourceType.java base= haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/Resource.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/AvailableResources.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/AllocationGrade.java base= haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/ResourceBlock.java base= haschildren=true contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/proposal/management/AllocatedBlock.java base=ResourceBlock haschildren=false contained=true referredto=false
Opening file META-INF/persistence.xml
setting models
setting mapping
/Users/pharriso/Work/tmp/ProposalDM/binding_coords_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_ivoa_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_proposal_model.xml
opening file STC_coords-v1.0.vo-dml.xml
opening file IVOA-v1.0.vo-dml.xml
opening file proposaldm.vo-dml.xml
opening file proposalManagement.vo-dml.xml
Generating Java - considering models coords and ivoa and proposal and proposalManagement

-------------------------------------------------------------------------------------------------------
-- Generating Java code for model ivoa [TBD].
-- last modification date of the model 2022-02-23T14:49:39Z
-------------------------------------------------------------------------------------------------------
    
Writing to Overall file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/ivoa/IvoaModel.java
package = org.ivoa.dm.ivoa
Writing package file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/ivoa/package.html
Writing package info file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/ivoa/package-info.java
Writing to jaxb index file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/ivoa/jaxb.index
1) Mapped type for ivoa:Unit = 'org.ivoa.vodml.stdtypes2.Unit'
1) Mapped type for ivoa:anyURI = 'String'
1) Mapped type for ivoa:boolean = 'Boolean'
1) Mapped type for ivoa:complex = 'org.ivoa.vodml.stdtypes.Complex'
1) Mapped type for ivoa:datetime = 'java.util.Date'
1) Mapped type for ivoa:integer = 'Integer'
1) Mapped type for ivoa:nonnegativeInteger = 'Integer'
1) Mapped type for ivoa:rational = 'org.ivoa.vodml.stdtypes.Rational'
1) Mapped type for ivoa:real = 'Double'
1) Mapped type for ivoa:string = 'String'
1) Mapped type for ivoa:identifier = 'org.ivoa.vodml.stdtypes2.Identifier'
1) Mapped type for ivoa:intIdentifier = 'org.ivoa.vodml.stdtypes2.IntIdentifier'
1) Mapped type for ivoa:stringIdentifier = 'org.ivoa.vodml.stdtypes2.StringIdentifier'
1) Mapped type for ivoa:ivorn = 'org.ivoa.vodml.stdtypes2.Ivorn'
1) Mapped type for ivoa:IntegerQuantity = 'org.ivoa.vodml.stdtypes2.IntegerQuantity'
1) Mapped type for ivoa:Quantity = 'org.ivoa.vodml.stdtypes2.Quantity'
1) Mapped type for ivoa:RealQuantity = 'org.ivoa.vodml.stdtypes2.RealQuantity'
Opening file META-INF/persistence.xml
setting models
setting mapping
/Users/pharriso/Work/tmp/ProposalDM/binding_coords_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_ivoa_model.xml
/Users/pharriso/Work/tmp/ProposalDM/binding_proposal_model.xml
opening file STC_coords-v1.0.vo-dml.xml
opening file IVOA-v1.0.vo-dml.xml
opening file proposaldm.vo-dml.xml
opening file proposalManagement.vo-dml.xml
Generating Java - considering models coords and ivoa and proposal and proposalManagement

-------------------------------------------------------------------------------------------------------
-- Generating Java code for model coords [TBD].
-- last modification date of the model 2022-02-23T14:49:39Z
-------------------------------------------------------------------------------------------------------
    
Writing to Overall file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/CoordsModel.java
package = org.ivoa.dm.stc.coords
Writing package file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/package.html
Writing package info file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/package-info.java
Writing to jaxb index file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/jaxb.index
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/Epoch.java base= haschildren=false contained=true referredto=false
Primitive type Epoch is being represented as a String - in general it is probably best to specialize primitive types with the binding mechanism to get desired representation/behavious
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/Handedness.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PolStateEnum.java base= haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/Coordinate.java base= haschildren=true contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/BinnedCoordinate.java base=Coordinate haschildren=true contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PixelIndex.java base=Coordinate BinnedCoordinate haschildren=false contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PhysicalCoordinate.java base=Coordinate haschildren=false contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/Point.java base=Coordinate haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/SphericalPoint.java base=Coordinate haschildren=false contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/EquatorialPoint.java base=Coordinate haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/GeocentricPoint.java base=Coordinate haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/TimeStamp.java base=Coordinate haschildren=true contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/TimeOffset.java base=Coordinate TimeStamp haschildren=false contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/TimeInstant.java base=Coordinate TimeStamp haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/JD.java base=Coordinate TimeStamp TimeInstant haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/MJD.java base=Coordinate TimeStamp TimeInstant haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/ISOTime.java base=Coordinate TimeStamp TimeInstant haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PolCoordinate.java base=Coordinate haschildren=true contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PolState.java base=Coordinate PolCoordinate haschildren=false contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/RefLocation.java base= haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/StdRefLocation.java base=RefLocation haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/CustomRefLocation.java base=RefLocation haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/CoordSpace.java base= haschildren=true contained=false referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/Axis.java base= haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/ContinuousAxis.java base=Axis haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/BinnedAxis.java base=Axis haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/DiscreteSetAxis.java base=Axis haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/CoordFrame.java base= haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/GenericFrame.java base=CoordFrame haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/SpaceFrame.java base=CoordFrame haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/TimeFrame.java base=CoordFrame haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/AstroCoordSystem.java base=CoordSys haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PixelCoordSystem.java base=CoordSys haschildren=false contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PixelSpace.java base=CoordSpace haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/CoordSys.java base= haschildren=true contained=false referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PhysicalCoordSys.java base=CoordSys haschildren=true contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/GenericSys.java base=CoordSys PhysicalCoordSys haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/SpaceSys.java base=CoordSys PhysicalCoordSys haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/TimeSys.java base=CoordSys PhysicalCoordSys haschildren=false contained=true referredto=true
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/PhysicalCoordSpace.java base=CoordSpace haschildren=true contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/GenericCoordSpace.java base=CoordSpace PhysicalCoordSpace haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/SphericalCoordSpace.java base=CoordSpace PhysicalCoordSpace haschildren=false contained=true referredto=false
Writing to Class file /Users/pharriso/Work/tmp/ProposalDM/build/generated/sources/vodml/java/org/ivoa/dm/stc/coords/CartesianCoordSpace.java base=CoordSpace PhysicalCoordSpace haschildren=false contained=true referredto=false
Opening file META-INF/persistence.xml

BUILD SUCCESSFUL in 17s
6 actionable tasks: 6 executed
% 
```

