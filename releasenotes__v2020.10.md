## NXDL 2020.10

* **date/time**: 2020-12-08 13:02:30.378944
* **release**: [v2020.10](https://github.com/nexusformat/definitions/releases/tag/v2020.10)
* **documentation**: [PDF](https://github.com/nexusformat/definitions/blob/master/legacy_docs/nexus-v2020.10-2020-12-08-0649b8a4.pdf)
* **milestone**: [NXDL 2020.10](https://api.github.com/repos/nexusformat/definitions/milestones/9)

section | quantity
-----  |  -----
[New Tags](#tags) | 2
[Pull Requests](#pull-requests) | 50
[Issues](#issues) | 58
[Commits](#commits) | 241

### Tags

tag | date | name
-----  |  -----  |  -----
[69b7168](https://github.com/nexusformat/definitions/commit/69b7168e478ba525528c5781d3459c1327b6a993) | 2020-05-01 | NXcanSAS-1.1
[0649b8a](https://github.com/nexusformat/definitions/commit/0649b8a45f943688491f77bd24300b3a582e6276) | 2020-12-08 | v2020.10

### Pull Requests

pull request | date | state | title
-----  |  -----  |  -----  |  -----
[#671](https://github.com/nexusformat/definitions/pull/671) | 2020-12-03 | merged | clarify naming convention
[#682](https://github.com/nexusformat/definitions/pull/682) | 2020-12-06 | merged | Clarify how beam_center_x and beam_center_y are used
[#683](https://github.com/nexusformat/definitions/pull/683) | 2020-12-03 | merged | refactor anyUnitsAttr - re-examine
[#754](https://github.com/nexusformat/definitions/pull/754) | 2020-11-24 | closed | Using HTTPS instead of HTTP for google search request
[#761](https://github.com/nexusformat/definitions/pull/761) | 2020-12-03 | merged | document plot title and axis labels
[#767](https://github.com/nexusformat/definitions/pull/767) | 2020-12-06 | merged | Add note to clarify that variants can be used to specify multiple usecases in NXmx's NXbeam
[#773](https://github.com/nexusformat/definitions/pull/773) | 2020-12-03 | merged | NXcanSAS/radiation field deprecated
[#774](https://github.com/nexusformat/definitions/pull/774) | 2020-12-06 | merged | NXmx: NXbeam can be on sample or instrument
[#776](https://github.com/nexusformat/definitions/pull/776) | 2020-12-08 | merged | Add ORCID as a field to NXuser
[#777](https://github.com/nexusformat/definitions/pull/777) | 2020-12-08 | merged | Fix spelling in schema definition
[#779](https://github.com/nexusformat/definitions/pull/779) | 2020-12-08 | closed | Add display precision field attribute for #778
[#780](https://github.com/nexusformat/definitions/pull/780) | 2020-12-03 | merged | about simple plotting and NXdata
[#784](https://github.com/nexusformat/definitions/pull/784) | 2020-12-08 | merged | NXroot. Use NX_DATE_TIME and not NX_CHAR
[#790](https://github.com/nexusformat/definitions/pull/790) | 2020-12-03 | merged | add @creator_version
[#793](https://github.com/nexusformat/definitions/pull/793) | 2020-11-11 | merged | Changes to definitions for NXmx Gold Standard.  Includes changes to NXdl
[#799](https://github.com/nexusformat/definitions/pull/799) | 2020-11-19 | merged | Added missing required dim fields
[#802](https://github.com/nexusformat/definitions/pull/802) | 2020-12-03 | merged | clarify hierarchy of different detector group base classes
[#804](https://github.com/nexusformat/definitions/pull/804) | 2020-12-08 | merged | Remove X, Y and Z from NXdetector symbol table
[#806](https://github.com/nexusformat/definitions/pull/806) | 2020-12-03 | merged | recommend providing time zone in NX_DATE_TIME
[#808](https://github.com/nexusformat/definitions/pull/808) | 2020-12-03 | merged | reserved prefixes for names
[#809](https://github.com/nexusformat/definitions/pull/809) | 2020-12-03 | merged | consistent naming of parent_child fields
[#811](https://github.com/nexusformat/definitions/pull/811) | 2020-12-03 | merged | add nexpy/nexusformat python package to utilities page 
[#813](https://github.com/nexusformat/definitions/pull/813) | 2020-12-03 | merged | @default for every base class except NXdata
[#817](https://github.com/nexusformat/definitions/pull/817) | 2020-12-03 | merged | deprecate 2 fields in NXsample
[#818](https://github.com/nexusformat/definitions/pull/818) | 2020-12-03 | merged | add NXdata/@auxiliary_signals  attribute
[#819](https://github.com/nexusformat/definitions/pull/819) | 2020-11-24 | merged | Symbol tables were added to def's that did not have them
[#822](https://github.com/nexusformat/definitions/pull/822) | 2020-12-08 | merged | Fix spelling
[#823](https://github.com/nexusformat/definitions/pull/823) | 2020-12-06 | merged | NXlog: use average_value_errors instead average_value_error
[#824](https://github.com/nexusformat/definitions/pull/824) | 2020-12-06 | merged | NXmonochromator: deprecate _error fields
[#825](https://github.com/nexusformat/definitions/pull/825) | 2020-12-06 | merged | NXsnsevent and NXsnshisto: deprecate _error fields
[#827](https://github.com/nexusformat/definitions/pull/827) | 2020-12-03 | merged | resolve problems identified when building the Sphinx documentation
[#833](https://github.com/nexusformat/definitions/pull/833) | 2020-12-03 | merged | Indicate that CIF is the preferred geometry style now
[#834](https://github.com/nexusformat/definitions/pull/834) | 2020-12-03 | merged | add 5 interpretation attribute values for color images
[#839](https://github.com/nexusformat/definitions/pull/839) | 2020-12-03 | merged | NXMX:  incident_wavelength_weight  --->   incident_wavelength_weights
[#840](https://github.com/nexusformat/definitions/pull/840) | 2020-12-03 | merged | Add _mask as a reserved suffix.
[#843](https://github.com/nexusformat/definitions/pull/843) | 2020-12-03 | merged | DOC: note the `target` attribute does not work for external file links
[#844](https://github.com/nexusformat/definitions/pull/844) | 2020-12-08 | merged | Fix latex build for #828
[#845](https://github.com/nexusformat/definitions/pull/845) | 2020-12-03 | merged | DOC: clarify target value is a suggestion
[#846](https://github.com/nexusformat/definitions/pull/846) | 2020-12-03 | merged | group doc element needs more description
[#847](https://github.com/nexusformat/definitions/pull/847) | 2020-12-08 | merged | Update URLs to correct destinations
[#848](https://github.com/nexusformat/definitions/pull/848) | 2020-12-03 | merged | clarify notation of tree structure
[#849](https://github.com/nexusformat/definitions/pull/849) | 2020-12-03 | merged | clarify in manual about mailing list subscriptions 
[#853](https://github.com/nexusformat/definitions/pull/853) | 2020-12-03 | merged | consistent documentation of group @axes attribute
[#859](https://github.com/nexusformat/definitions/pull/859) | 2020-12-08 | merged | Add _errors to NXreflections
[#860](https://github.com/nexusformat/definitions/pull/860) | 2020-12-03 | merged | Marks NXspecdata as deprecated.
[#861](https://github.com/nexusformat/definitions/pull/861) | 2020-12-03 | merged | NXmx: add version attribute
[#866](https://github.com/nexusformat/definitions/pull/866) | 2020-12-08 | merged | NXdetector: move start_time & end_time OUT of efficiency group
[#868](https://github.com/nexusformat/definitions/pull/868) | 2020-12-03 | merged | Move CI from travis-ci to Github Actions
[#872](https://github.com/nexusformat/definitions/pull/872) | 2020-12-08 | merged | Add entry_identifier_uuid to NXentry
[#873](https://github.com/nexusformat/definitions/pull/873) | 2020-12-08 | merged | Add BLUESKY_ as a reserved prefix

### Issues

issue | date | title
-----  |  -----  |  -----
[#541](https://github.com/nexusformat/definitions/issues/541) | 2020-10-19 | datarules.rst contains information on 2014 discussions
[#544](https://github.com/nexusformat/definitions/issues/544) | 2020-11-03 | clarify how to name fields and groups
[#600](https://github.com/nexusformat/definitions/issues/600) | 2020-10-25 | Target attributes in application definitions
[#639](https://github.com/nexusformat/definitions/issues/639) | 2020-10-19 | adjust NXlog to be consistent with #634
[#640](https://github.com/nexusformat/definitions/issues/640) | 2020-10-19 | adjust NXdata to be consistent with #634 
[#728](https://github.com/nexusformat/definitions/issues/728) | 2020-01-28 | GitHub API authentication has changed : affects the release process
[#755](https://github.com/nexusformat/definitions/issues/755) | 2020-02-20 | Definition of axis ... in a NXdata
[#756](https://github.com/nexusformat/definitions/issues/756) | 2020-02-18 | add UTF-8 to index
[#757](https://github.com/nexusformat/definitions/issues/757) | 2020-06-04 | How to add extra attributes and avoid conflicts with NeXus in the future?
[#758](https://github.com/nexusformat/definitions/issues/758) | 2020-02-20 | Why 40 index entries for "description (field attribute)" to NXreflections?
[#759](https://github.com/nexusformat/definitions/issues/759) | 2020-10-20 | group doc element needs more description
[#760](https://github.com/nexusformat/definitions/issues/760) | 2020-03-04 | How to set the title of an NXdata?
[#762](https://github.com/nexusformat/definitions/issues/762) | 2020-04-24 | [NXtomo] Need user flags
[#763](https://github.com/nexusformat/definitions/issues/763) | 2020-03-25 | No documentation of DATASETNAME_weights
[#764](https://github.com/nexusformat/definitions/issues/764) | 2020-03-25 | replace "is" with "=="
[#766](https://github.com/nexusformat/definitions/issues/766) | 2020-05-01 | Add note re: variants to NXmx's NXbeam
[#768](https://github.com/nexusformat/definitions/issues/768) | 2020-10-20 | clarify the notation used in tree structure
[#769](https://github.com/nexusformat/definitions/issues/769) | 2020-11-03 | reserved prefixes for names
[#770](https://github.com/nexusformat/definitions/issues/770) | 2020-11-03 | Ask NIAC to delegate permission to manage list of reserved prefixes
[#771](https://github.com/nexusformat/definitions/issues/771) | 2020-09-30 | Make NeXus terminology machine resolvable
[#772](https://github.com/nexusformat/definitions/issues/772) | 2020-04-29 | add NeXus entry
[#775](https://github.com/nexusformat/definitions/issues/775) | 2020-06-11 | contributed vs application definitions
[#778](https://github.com/nexusformat/definitions/issues/778) | 2020-09-09 | Add a display precision attribute to fields
[#781](https://github.com/nexusformat/definitions/issues/781) | 2020-11-03 | Request to reserve SILX_ name prefix
[#782](https://github.com/nexusformat/definitions/issues/782) | 2020-09-09 | NXmx: offset attributes should be NX_NUMBER
[#783](https://github.com/nexusformat/definitions/issues/783) | 2020-10-13 | NXroot - Wrong type for @file_time and @file_update_time
[#786](https://github.com/nexusformat/definitions/issues/786) | 2020-11-24 | NXfluo: uses a symbol to specify a dim 'value' that was not previously defined in the symbols table
[#787](https://github.com/nexusformat/definitions/issues/787) | 2020-11-24 | NXstxm: missing rank value in dimensions specification
[#788](https://github.com/nexusformat/definitions/issues/788) | 2020-11-24 | NXstxm: symbol case sensitivity not consistent
[#789](https://github.com/nexusformat/definitions/issues/789) | 2020-11-03 | Missing @creator_version in NXroot
[#791](https://github.com/nexusformat/definitions/issues/791) | 2020-11-03 | Inconsistent field naming
[#794](https://github.com/nexusformat/definitions/issues/794) | 2020-10-20 | clarify in manual about mailing list subscriptions
[#795](https://github.com/nexusformat/definitions/issues/795) | 2020-11-03 | Can we take NIAC votes on GitHub?
[#796](https://github.com/nexusformat/definitions/issues/796) | 2020-09-18 | NXlog example ISO8601 has typo
[#797](https://github.com/nexusformat/definitions/issues/797) | 2020-09-18 | NXdisk_chopper typo in ISO8601 example
[#800](https://github.com/nexusformat/definitions/issues/800) | 2020-11-24 | Symbols used in definition(s) that have not been specified in a Symbols table
[#801](https://github.com/nexusformat/definitions/issues/801) | 2020-10-12 | how do detector  base classes relate?
[#803](https://github.com/nexusformat/definitions/issues/803) | 2020-10-12 | Remove reference to X, Y and Z from NXdetector symbols table
[#805](https://github.com/nexusformat/definitions/issues/805) | 2020-10-19 | recommend including time zone in NX_DATE_TIME
[#810](https://github.com/nexusformat/definitions/issues/810) | 2020-10-19 | add nexpy/nexusformat python package to utilities page
[#812](https://github.com/nexusformat/definitions/issues/812) | 2020-10-19 | Confirm that default attribute is allowed for any group that is not NXdata
[#814](https://github.com/nexusformat/definitions/issues/814) | 2020-10-20 | Attribute Mask and Normalisation
[#815](https://github.com/nexusformat/definitions/issues/815) | 2020-10-19 | NXdata auxiliary signals
[#816](https://github.com/nexusformat/definitions/issues/816) | 2020-10-19 | NXenvironment (note: applies to NXsample base class)
[#820](https://github.com/nexusformat/definitions/issues/820) | 2020-10-19 | adjust NXmonochromator to be consistent with #634
[#826](https://github.com/nexusformat/definitions/issues/826) | 2020-10-20 | documentation build errors
[#829](https://github.com/nexusformat/definitions/issues/829) | 2020-10-20 | “rgbimage”, “rgbaimage”, ...
[#830](https://github.com/nexusformat/definitions/issues/830) | 2020-10-19 | CIF style marked as preferred method ... 
[#831](https://github.com/nexusformat/definitions/issues/831) | 2020-11-03 | Vote on proposal for NXdata axes ... 
[#832](https://github.com/nexusformat/definitions/issues/832) | 2020-10-19 | Clarification decision: ... 
[#835](https://github.com/nexusformat/definitions/issues/835) | 2020-10-21 | Schema URL in NXDL template file
[#837](https://github.com/nexusformat/definitions/issues/837) | 2020-10-20 | NXmx: incident_wavelength_weight   -->  incident_wavelength_weights
[#838](https://github.com/nexusformat/definitions/issues/838) | 2020-11-04 | NXmx needs a version number
[#841](https://github.com/nexusformat/definitions/issues/841) | 2020-10-25 | DOC NeXus Target Attribute: only works for internal links
[#851](https://github.com/nexusformat/definitions/issues/851) | 2020-10-26 | inconsistent documentation group @axes attribute
[#852](https://github.com/nexusformat/definitions/issues/852) | 2020-10-26 | Clarify documentation of field @axes attribute
[#856](https://github.com/nexusformat/definitions/issues/856) | 2020-11-03 | deprecate NXspecdata
[#865](https://github.com/nexusformat/definitions/issues/865) | 2020-12-08 | [NXdetector] Bug on documentation layout?

### Commits

commit | date | message
-----  |  -----  |  -----
[ccbcec5](https://github.com/nexusformat/definitions/commit/ccbcec568356feb481f6330e7100ca71f70b3b61) | 2017-03-12 | fixes #545
[6f6f0de](https://github.com/nexusformat/definitions/commit/6f6f0dedd288be5e402dd26a92c468eb8845e5cd) | 2017-04-05 | refs #545
[b560eaf](https://github.com/nexusformat/definitions/commit/b560eaf43e7793d6d9a788e981404245e5d0cf1f) | 2017-04-05 | refs #555, needs to be tested
[e879f16](https://github.com/nexusformat/definitions/commit/e879f164a6fdbae4a5ee6e5d47441a921175571f) | 2017-04-09 | #555 docs
[ef2fdcc](https://github.com/nexusformat/definitions/commit/ef2fdcc01b642f98b003bb2b32da8de95f27f357) | 2017-04-09 | refs #555 docs
[43c4570](https://github.com/nexusformat/definitions/commit/43c457032a06d86c89294b10434fdebddee8bb65) | 2017-04-09 | refs #555 Sphinx
[aa45ca9](https://github.com/nexusformat/definitions/commit/aa45ca99e53da275003b8dcb075601a32968f444) | 2017-04-09 | refs #555 Sphinx syntax
[aa792b1](https://github.com/nexusformat/definitions/commit/aa792b19d7ba47438e363be4f6d0363e546105b8) | 2017-04-09 | refs #555: Merge remote-tracking branch 'origin/master' into
[9c72b75](https://github.com/nexusformat/definitions/commit/9c72b7553a2104d83c7eadaf21385378f68a8b60) | 2019-02-06 | Proposed changes for NXmx, NXdata and NXdetector to reduce validation
[e27f4e2](https://github.com/nexusformat/definitions/commit/e27f4e250b67eb879083c5542a88985c7067f93a) | 2019-07-28 | DOC #544
[f9d3497](https://github.com/nexusformat/definitions/commit/f9d34979176862c037ce7d840b9968cb4014a791) | 2019-10-13 | Merge branch 'master' of https://github.com/nexusformat/definitions
[e976246](https://github.com/nexusformat/definitions/commit/e976246398d2f294f14f0b6f44a5d378f9363a58) | 2019-10-14 | Update HDRMX definitions for proposed "gold standard" as of 13 Oct 19 -- HJB
[5e7a278](https://github.com/nexusformat/definitions/commit/5e7a278ff27108b2fb15e9ae057d9a695b839c1e) | 2019-10-14 | For NXmx make NXbeam in /entry/instrument/beam mandatory and omit
[513e4be](https://github.com/nexusformat/definitions/commit/513e4beb6d4ad955f83a80b3b9c9a92bf9a4c454) | 2019-10-14 | Ensure groups and fields are properly flagged as optional if
[ddbfe44](https://github.com/nexusformat/definitions/commit/ddbfe4474e4bc5822ef2658509e7004f6d0ad907) | 2019-10-19 | NXsample/NXtransformations must be optional for XFEL use.
[023eb81](https://github.com/nexusformat/definitions/commit/023eb81f93eed91572b345ea5305615204dbccca) | 2019-10-20 | Fix missing ranks on group_index, group_parent.
[a1a8c62](https://github.com/nexusformat/definitions/commit/a1a8c62aaa949681a7a490b7ede451dfb27b6fc5) | 2019-11-03 | Add support for recommended attribute as a form of optional and use
[1032f99](https://github.com/nexusformat/definitions/commit/1032f9916c1593820441fa60390d247de59fb948) | 2019-11-07 | Make depends_on and NXtransformations mandatory in NXdetector and NXsample.
[1a4be79](https://github.com/nexusformat/definitions/commit/1a4be79dd8aa36611d11767a6791139863eebd6d) | 2019-11-07 | Fix indentations -- HJB
[e810e31](https://github.com/nexusformat/definitions/commit/e810e311ad6f103e71922515770e8298e13fea20) | 2019-11-07 | Fix indentation error in time_zone doc -- HJB
[f9ae29c](https://github.com/nexusformat/definitions/commit/f9ae29cf2c019c74318f9eb60ecd6900d1c21c9c) | 2019-11-08 | Redo time_zone field.
[2d90812](https://github.com/nexusformat/definitions/commit/2d90812fb11bb0fca2fb4f1c32b721179a86dcc9) | 2019-11-21 | Change NXmx sensor_material and sensor_thickness to required
[c61d348](https://github.com/nexusformat/definitions/commit/c61d348a784613379fd06498d586a96df957c700) | 2020-01-05 | Add end_time_estimated as required, make start_time required.  Leave
[87f1cc9](https://github.com/nexusformat/definitions/commit/87f1cc9f9fbaf1c8dce418cd1afda769ce878768) | 2020-01-27 | Update for 2020 Code Camp changes up to 26Jan20
[a64d7fb](https://github.com/nexusformat/definitions/commit/a64d7fbd7f9744e660b7094a048b67d4baf985f9) | 2020-01-27 | Fix typo in NXmx
[3874cc8](https://github.com/nexusformat/definitions/commit/3874cc8e604c1f02665e8cb7572b82e1e3c47a4b) | 2020-01-28 | Resolve some differences with Gold Standard paper -- HJB
[4d7df42](https://github.com/nexusformat/definitions/commit/4d7df42d1120ce6b9bd84c628baf4f89bc83140e) | 2020-01-31 | [releng] Publish the manual for v2020.1 release
[0347171](https://github.com/nexusformat/definitions/commit/03471710b48c1c8ae85c11a6047cff961fc437d0) | 2020-01-31 | Update CHANGES with release
[37608f6](https://github.com/nexusformat/definitions/commit/37608f6e9b45f821c6edd95b36e6eade50a76a78) | 2020-01-31 | Update CHANGES.rst
[c3d342f](https://github.com/nexusformat/definitions/commit/c3d342f39bf05dcf59a6bbd7e88b0838bf11651f) | 2020-01-31 | Update CHANGES.rst
[e15edcf](https://github.com/nexusformat/definitions/commit/e15edcf7ba5665d78c68ea89b20b1665ac676299) | 2020-02-13 | use https
[3a88c93](https://github.com/nexusformat/definitions/commit/3a88c936b95a775ef3023fe2abc86bb49a89ba04) | 2020-02-18 | fixes #756
[312039f](https://github.com/nexusformat/definitions/commit/312039fd23229aa4cb43f3e1f1088a2c28a92027) | 2020-02-25 | fixes #760
[dae9592](https://github.com/nexusformat/definitions/commit/dae95923de3ec3451e2d8d432a29d7242b82f451) | 2020-02-25 | LGTM #761 syntax
[3789b09](https://github.com/nexusformat/definitions/commit/3789b099ff4a9fb6514b6213d02e85a2f386a804) | 2020-02-28 | no empty tables, actual tag dates
[fbc8c0c](https://github.com/nexusformat/definitions/commit/fbc8c0c64256b15d21e42298b6cd5729c59bc1ee) | 2020-03-04 | Merge pull request #761 from nexusformat/760-plot-title
[4511c10](https://github.com/nexusformat/definitions/commit/4511c10a82831ac0d292ab07852cabbd5c8dd8a4) | 2020-03-04 | Merge branch 'master' into anyUnitsAttr_555
[c97dfcf](https://github.com/nexusformat/definitions/commit/c97dfcf86d35f633bc0dc65782b1c45729f0aefb) | 2020-03-04 | BUG #683 attributes are optional, not minOccurs
[29b05bf](https://github.com/nexusformat/definitions/commit/29b05bff8be934614234f5a6d47de451605bf87c) | 2020-03-04 | BUG #683 attributes cannot have a units attribute
[c9a8197](https://github.com/nexusformat/definitions/commit/c9a819716177c35d9f344d0a73b868742fcb1402) | 2020-03-25 | fixes #764
[135ddd4](https://github.com/nexusformat/definitions/commit/135ddd421f6ff343729d40f007d2e691183ac103) | 2020-03-25 | fixes #763
[a992b2d](https://github.com/nexusformat/definitions/commit/a992b2d6b1cd0e25a9ce59d7ef37e4e05f2a87c6) | 2020-04-24 | add "class path" to index
[8721807](https://github.com/nexusformat/definitions/commit/87218078ce09cce8569931f4518e6d575eabd223) | 2020-05-01 | fixes #765 NXcanSAS/radiation field deprecated
[dbea127](https://github.com/nexusformat/definitions/commit/dbea1273eaad6a7227aa9c931f10894c343d9587) | 2020-05-01 | Merge pull request #773 from nexusformat/765-NXcanSAS-radiation
[69b7168](https://github.com/nexusformat/definitions/commit/69b7168e478ba525528c5781d3459c1327b6a993) | 2020-05-01 | MNT #765 for NXcanSAS v1.1
[a6b6fdb](https://github.com/nexusformat/definitions/commit/a6b6fdb57d02be02246de8a87f59bb26600d2e31) | 2020-05-01 | Add note to clarify that variants can be used to specify multiple use cases in NXmx's NXbeam
[63cf090](https://github.com/nexusformat/definitions/commit/63cf0905db227d9775d62b2fc38e2c73234bc003) | 2020-05-01 | Code review and add softlink to Design-Variants.
[0df6267](https://github.com/nexusformat/definitions/commit/0df626740fefdbdd328101187bf1e91b0f64c0a3) | 2020-05-01 | Bugfix
[f438731](https://github.com/nexusformat/definitions/commit/f43873134ac17a17a3588371b115c28716977cce) | 2020-05-10 | Pick up recent changes from nexusformat defintions and clean up
[511ceaa](https://github.com/nexusformat/definitions/commit/511ceaa0901da3ee0a48f1be0b4927c54edfdf11) | 2020-05-10 | Remove three extraneous tabs -- HJB
[0354d36](https://github.com/nexusformat/definitions/commit/0354d36447ed2a1553d90ac16553e68e5c98dbae) | 2020-05-27 | NXmx: change NXbeam to optional on sample but note it should be specified either in NXbeam or NXinstrument
[0d74ccb](https://github.com/nexusformat/definitions/commit/0d74ccbeb781f42ed65b51fce5a20fdde8a92d16) | 2020-06-01 | Add ORCID as a field to NXuser (#776)
[cc0664c](https://github.com/nexusformat/definitions/commit/cc0664c84c469a4869fff7e632e01dc087bf6284) | 2020-06-01 | Set sample/transformations minOccurs=0 to support xfels and match current documentation
[48e9a54](https://github.com/nexusformat/definitions/commit/48e9a54e7690dc3eaaa147d18e04e31758420589) | 2020-06-03 | DOC #778
[66d70f4](https://github.com/nexusformat/definitions/commit/66d70f4d2fb53b85becc136052e8b12ecdc069b7) | 2020-06-03 | Fix spelling and mixed indentations, and remove trailing spaces in schema definition
[9402835](https://github.com/nexusformat/definitions/commit/9402835c4d574886c96e5e391c9cacd09f8bca05) | 2020-06-04 | Clarify how beam_center_x and beam_center_y are used if the depends_on field is not present
[5ac90c9](https://github.com/nexusformat/definitions/commit/5ac90c984a73a9949f584f902d096d76b56aa2ba) | 2020-06-04 | Merge pull request #1 from phyy-nx/transformations_minOccurs
[992a585](https://github.com/nexusformat/definitions/commit/992a585b6bb3999c16b901729722b6c81c19d18a) | 2020-06-06 | Merge pull request #780 from nexusformat/778-scope
[afc0138](https://github.com/nexusformat/definitions/commit/afc01384b6b06bb8990c923c31fc11b34b5a257f) | 2020-06-13 | Set explicit type NX_NUMBER for vector and offset attributes -- HJB
[90a5a2d](https://github.com/nexusformat/definitions/commit/90a5a2dd8780faac1d5fda72f96464dd4f8bf875) | 2020-06-26 | NXroot file_time units 
[2c7f090](https://github.com/nexusformat/definitions/commit/2c7f09017b4565258e13431586603412479b6f7c) | 2020-07-03 | add @creator_version
[8be1584](https://github.com/nexusformat/definitions/commit/8be1584a7a1c400a4572422abb0cbf9b5cb4484a) | 2020-07-06 | Update NXmx.nxdl.xml for IUCrJ proofs
[6971682](https://github.com/nexusformat/definitions/commit/6971682e65da020dcb5dc6e3cab3a29e554c3222) | 2020-07-07 | Fix two typos -- HJB
[9a16eb1](https://github.com/nexusformat/definitions/commit/9a16eb159c063a4e91acc114d865186191a42b4a) | 2020-08-26 | Changes to definitions for NXmx Gold Standard.  Includes changes to NXdl
[0e7d76c](https://github.com/nexusformat/definitions/commit/0e7d76cc2f7fa128489324c341df16b021fc9309) | 2020-09-04 | Change from _error to _errors for flatfield and data
[1441160](https://github.com/nexusformat/definitions/commit/1441160417bf29eb35fb4abfc87ee69efeb27610) | 2020-09-07 | Update nxdl.xsd
[69b555e](https://github.com/nexusformat/definitions/commit/69b555e4f111913ef5f56a8cad67ee72085564da) | 2020-09-07 | Update nxdl.xsd
[50f7c00](https://github.com/nexusformat/definitions/commit/50f7c00e742fb9aa1d702a401d6e44725eef9885) | 2020-09-07 | Update NXmx.nxdl.xml
[1fe10e2](https://github.com/nexusformat/definitions/commit/1fe10e29991c32a31ddcfd49cb14df496e11820d) | 2020-09-09 | Update NXmx.nxdl.xml
[5bc00d9](https://github.com/nexusformat/definitions/commit/5bc00d99a0d01c3879383808db0dcf14e27b334f) | 2020-09-09 | Merge pull request #793 from nexusformat/gold_standard
[25fb309](https://github.com/nexusformat/definitions/commit/25fb309adbbfad341796603b67394af86d41c0b6) | 2020-09-09 | Merge branch 'master' into master
[835c5b0](https://github.com/nexusformat/definitions/commit/835c5b0def577fcd719faa6111e958598e9228f0) | 2020-09-18 | fixes #796
[8146ffb](https://github.com/nexusformat/definitions/commit/8146ffbc2ced4da3f69767b3dc9c5b67815b0e18) | 2020-09-18 | fixes #797
[f5e596a](https://github.com/nexusformat/definitions/commit/f5e596af971ce9e736403c8f9bf32eeb3de684bc) | 2020-09-18 | DOC #797
[1454a22](https://github.com/nexusformat/definitions/commit/1454a22d65b20f397dc6e48e1d5ed38090d3cb2f) | 2020-09-29 | Added missing required dim fields
[5504171](https://github.com/nexusformat/definitions/commit/5504171e95a878ffed5ca5519581d207d42dc253) | 2020-10-12 | Update NXdetector_module.nxdl.xml
[d63bcc1](https://github.com/nexusformat/definitions/commit/d63bcc1d2e436c55c96066404301eb620923da15) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[9ceff5b](https://github.com/nexusformat/definitions/commit/9ceff5bb185976adabceb11ef33bb7d31167daa5) | 2020-10-12 | Update NXdetector.nxdl.xml
[59bbaa2](https://github.com/nexusformat/definitions/commit/59bbaa237c7e2e7080d42d806b8c049e252a80a2) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[4116a00](https://github.com/nexusformat/definitions/commit/4116a002a1508321f646612110c56120d26dfe94) | 2020-10-12 | best to leave this out
[d165e57](https://github.com/nexusformat/definitions/commit/d165e5739c870c4c5c520647decaa8cb6725ab0b) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[f11b3e8](https://github.com/nexusformat/definitions/commit/f11b3e8441595ea6e02e1e87b8d0ae75b4f2cc8d) | 2020-10-12 | Update NXdetector_module.nxdl.xml
[6d95927](https://github.com/nexusformat/definitions/commit/6d95927d26f3fe095107b52f9ba992bae7b36f52) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[7d08686](https://github.com/nexusformat/definitions/commit/7d086862cd3ee7fd675d8116d155672a9f8051bc) | 2020-10-12 | Update NXdetector_module.nxdl.xml
[3632e12](https://github.com/nexusformat/definitions/commit/3632e129fae91ae082880d8330963bab0843cc77) | 2020-10-12 | Update NXmx.nxdl.xml
[aef20e3](https://github.com/nexusformat/definitions/commit/aef20e314d83ca7aa6716b4bec8ea335759880d6) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[f3280b1](https://github.com/nexusformat/definitions/commit/f3280b1019583f74dd0b35fc8e2e08d90457f5bf) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[164095b](https://github.com/nexusformat/definitions/commit/164095b4fba336f37729152831e32c857227d91e) | 2020-10-12 | Update NXmx.nxdl.xml
[33d610a](https://github.com/nexusformat/definitions/commit/33d610a071e2acf0fff606445697c3827e7750fb) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[2e29f72](https://github.com/nexusformat/definitions/commit/2e29f72ae926f5fec8d81f929393224a50c43358) | 2020-10-12 | dirst line MUST be on one line only
[cf9bf5a](https://github.com/nexusformat/definitions/commit/cf9bf5a30c1f7e78ef470d76e055676d73bb01a8) | 2020-10-12 | Update NXmx.nxdl.xml
[141159a](https://github.com/nexusformat/definitions/commit/141159ae2e0608aaf4246bcdfdce4523f78f51d4) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[abe4917](https://github.com/nexusformat/definitions/commit/abe4917652dcd97bde5fb3340f1be4bda14d665e) | 2020-10-12 | Update NXmx.nxdl.xml
[4363036](https://github.com/nexusformat/definitions/commit/4363036f65c624fe8418541c32c0e69d5a92d545) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[594a6b5](https://github.com/nexusformat/definitions/commit/594a6b5cb4e5d18a6681f0d1d0503e5ea3cd0912) | 2020-10-12 | Update NXdetector_group.nxdl.xml
[be5fdab](https://github.com/nexusformat/definitions/commit/be5fdabac2ac12471885b773024bf0e0e7ddaa27) | 2020-10-12 | Update NXmx.nxdl.xml
[1512b2b](https://github.com/nexusformat/definitions/commit/1512b2b6ef66b1cd2e85c7f3fc8e827e96c70b5d) | 2020-10-12 | Merge pull request #802 from nexusformat/801-detector-docstrings
[83c6322](https://github.com/nexusformat/definitions/commit/83c6322d2b696e7bcd7346ef3d8923f01c890396) | 2020-10-12 | Symbol tables were added to def's that did not have them
[d299b21](https://github.com/nexusformat/definitions/commit/d299b2169c684f48fe93f79a3c64039126c376bd) | 2020-10-12 | Remove X, Y and Z from NXdetector symbol table
[daa4416](https://github.com/nexusformat/definitions/commit/daa44168806d13c444300bedbbaf1e4eaee75838) | 2020-10-12 | Merge pull request #804 from nexusformat/no_xyz_in_detector_symbol_table
[5ceceb2](https://github.com/nexusformat/definitions/commit/5ceceb2b617a8def4f7ed76f343abbe613baacec) | 2020-10-13 | Merge pull request #784 from nexusformat/NXroot-patch-1
[bb7df5b](https://github.com/nexusformat/definitions/commit/bb7df5bc3fba6429e5d9a6973e2d028e6de45429) | 2020-10-13 | fixes #805
[9908fa3](https://github.com/nexusformat/definitions/commit/9908fa329abfa792da5bd31084bd05e4f15b6c22) | 2020-10-13 | DOC #805 remove trailing whitespace
[c4ad085](https://github.com/nexusformat/definitions/commit/c4ad085229651bdda83fa05c7abd264bb97eead6) | 2020-10-13 | DOC #805 reformat source
[e9ead3d](https://github.com/nexusformat/definitions/commit/e9ead3d78dae4562abdef6892579fbf1001477bd) | 2020-10-13 | DOC #769 add table of reserved prefixes
[0d2441b](https://github.com/nexusformat/definitions/commit/0d2441b7947af513285dc1a0d84bf68adad1f8a5) | 2020-10-13 | MNT #769 tab->space
[12a5f07](https://github.com/nexusformat/definitions/commit/12a5f07dbe941e4cc734c8a27bb133644f422d8a) | 2020-10-13 | DOC #791 consistent field names
[101da58](https://github.com/nexusformat/definitions/commit/101da58bd09d1141cbc9fc6b51f432d2c15fff4e) | 2020-10-13 | MNT #791 ignore VSCode editor's dir
[decff4a](https://github.com/nexusformat/definitions/commit/decff4a85108a820ac2d99d082bce14fb22230e6) | 2020-10-13 | DOC #810
[71c47eb](https://github.com/nexusformat/definitions/commit/71c47ebf96ef2db30e1aaa927fa8c5138bd2f315) | 2020-10-13 | MNT #810 remove extra labels
[e06f511](https://github.com/nexusformat/definitions/commit/e06f5118b5546f4d4e039560df0e04b1fd3c1d6a) | 2020-10-14 | DOC #544 new regexp
[a380740](https://github.com/nexusformat/definitions/commit/a3807402f0383ea727744af8fe58ae80a1113bf9) | 2020-10-14 | Merge branch 'master' into 544-clarify-naming-convention
[c5a76a7](https://github.com/nexusformat/definitions/commit/c5a76a75821246a1196a99213f88c63a3f8b29e8) | 2020-10-14 | DOC #544
[c45cbd8](https://github.com/nexusformat/definitions/commit/c45cbd86fcf85b64031a19a7a645d471bd28ed76) | 2020-10-14 | MNT #544 revised reg exp
[2e6da27](https://github.com/nexusformat/definitions/commit/2e6da27ed2b685071da75b2b8bb2fbfc6847bb90) | 2020-10-14 | DOC #544 typo
[27a6a1e](https://github.com/nexusformat/definitions/commit/27a6a1e41307d5c0e02fd70e850ee7cbc21a34ff) | 2020-10-14 | DOC #811 per review
[0cf09ba](https://github.com/nexusformat/definitions/commit/0cf09baf97599af8f9bbb87c9dacf4e8447796d6) | 2020-10-14 | DOC #791 change the metaphor
[b961d10](https://github.com/nexusformat/definitions/commit/b961d1081e70d4f0d9febd118c4b9b902a6ba77c) | 2020-10-14 | DOC #791 shorter
[1abaa1f](https://github.com/nexusformat/definitions/commit/1abaa1fb288116ea7950500cb721f17bcb3ffa64) | 2020-10-14 | DOC #769 per review
[5bfbbcf](https://github.com/nexusformat/definitions/commit/5bfbbcfcfa4a78ecd3db23209a328b411ae951ba) | 2020-10-15 | MNT #555 per review
[b4f08d8](https://github.com/nexusformat/definitions/commit/b4f08d8dd7f6ca1a1cad8cf4b6c7d1c34fb5b999) | 2020-10-15 | Merge pull request #683 from nexusformat/anyUnitsAttr_555
[a12f769](https://github.com/nexusformat/definitions/commit/a12f769722333bb06a3a8d0f2d2cde11d6e73af4) | 2020-10-16 | Revert "DOC #805 reformat source"
[8dc3bf6](https://github.com/nexusformat/definitions/commit/8dc3bf65fc36c9aac2519a60840299febc28f317) | 2020-10-16 | Revert "DOC #805 remove trailing whitespace"
[0174144](https://github.com/nexusformat/definitions/commit/017414418140b6de4623fb4bc2c6395f6258a77d) | 2020-10-19 | fixes #812
[d31c5fb](https://github.com/nexusformat/definitions/commit/d31c5fb1669f35e55e520f29e3540feed5ef37b7) | 2020-10-19 | fixes #816
[63ed5cd](https://github.com/nexusformat/definitions/commit/63ed5cddd29ea11d7772b4f979b3731962950c46) | 2020-10-19 | MNT #816
[07ef3fa](https://github.com/nexusformat/definitions/commit/07ef3fa06ebf21fc7a8334cdfaf4022d90e2868d) | 2020-10-19 | Merge pull request #817 from nexusformat/816-NXsample
[a0aeb92](https://github.com/nexusformat/definitions/commit/a0aeb92aeb2bc47fa2673457926db41135044240) | 2020-10-19 | fixes #815
[f7dce89](https://github.com/nexusformat/definitions/commit/f7dce890543eb7b0a0d1edcf20c51f9c7cc9817a) | 2020-10-19 | MNT #815
[5e4fa48](https://github.com/nexusformat/definitions/commit/5e4fa4808a469cafe83804d0ed61d0868e7bb816) | 2020-10-19 | fixed indentation
[a1490ad](https://github.com/nexusformat/definitions/commit/a1490add2a03fd9a793953e981b27d4e12e856a5) | 2020-10-19 | Removed new paragraph which upset Travis
[20a1503](https://github.com/nexusformat/definitions/commit/20a1503753a638299e7cc2de3a5e1815bb313652) | 2020-10-19 | MNT #815 per review
[43960a1](https://github.com/nexusformat/definitions/commit/43960a16919d663cbe7c0e0ddcacb4ae52cdca67) | 2020-10-19 | Merge pull request #818 from nexusformat/815-NXdata-auxiliary_signals
[4f826b3](https://github.com/nexusformat/definitions/commit/4f826b336a1e8e4483fd10c2fc430ffe3c2fd603) | 2020-10-19 | clarified the definition for "sensor_size", "region_origin" and "region_size"
[6082d56](https://github.com/nexusformat/definitions/commit/6082d56a868378f2fb97586c9a80424c192b4c61) | 2020-10-19 | remove the specification of fast and slow in "sensor_size" doc string
[d4c001e](https://github.com/nexusformat/definitions/commit/d4c001e6dc0dad698dafff7f46ada7d5afff494c) | 2020-10-19 | Fix spelling
[c9f35da](https://github.com/nexusformat/definitions/commit/c9f35dad918a4429a691ad73be35d3c21cdc1354) | 2020-10-19 | Update NXlog.nxdl.xml
[615df1e](https://github.com/nexusformat/definitions/commit/615df1e199cbab0f702732a0b0fc44d584b4164a) | 2020-10-19 | Merge pull request #811 from nexusformat/810-nexusformat
[614807e](https://github.com/nexusformat/definitions/commit/614807e20388cab3bed3bd207f27ae3eb02712e9) | 2020-10-19 | NXmonochromator: deprecate _error fields
[066f642](https://github.com/nexusformat/definitions/commit/066f642cccf10f41bdb415156d7fcbb495200a82) | 2020-10-19 | NXsnshisto.nxdl.xml: deprecate average_value_error
[1788d02](https://github.com/nexusformat/definitions/commit/1788d021402f0be1c59f14924a1b348946703d50) | 2020-10-19 | NXsnsevent.nxdl.xml: deprecate average_value_error
[f1d28d6](https://github.com/nexusformat/definitions/commit/f1d28d6af938cdc114af722882d50ee2bcebd31a) | 2020-10-19 | Missing closing tag
[f0c700b](https://github.com/nexusformat/definitions/commit/f0c700bede3c501b55600d949f9328cbfac6cdf6) | 2020-10-19 | Bugfix
[ca2f1db](https://github.com/nexusformat/definitions/commit/ca2f1db7859d4ba54e157700841513d45be5998b) | 2020-10-19 | DOC #805 per review
[928162b](https://github.com/nexusformat/definitions/commit/928162bf405d1d97f9adfbc615cd358d6dd5f574) | 2020-10-19 | DOC #805
[effaa2b](https://github.com/nexusformat/definitions/commit/effaa2bb10390021f85ab7bbaf32e4a645e42ada) | 2020-10-19 | DOC #805
[cbc1cf0](https://github.com/nexusformat/definitions/commit/cbc1cf0e8b812b0d75480f65236ec9c6c322ce82) | 2020-10-19 | Merge pull request #806 from nexusformat/805-time_zone
[6530399](https://github.com/nexusformat/definitions/commit/653039979782744a35ee2d1ee66e504e5af30fb3) | 2020-10-19 | Merge pull request #824 from nexusformat/fix_820_deprecate_error
[93d819f](https://github.com/nexusformat/definitions/commit/93d819f335d542233200114c714cbd4826337da8) | 2020-10-19 | Merge pull request #823 from nexusformat/fix_634_deprecate_error
[bf6702f](https://github.com/nexusformat/definitions/commit/bf6702f26e6490baf280b933b89af7feb84406ee) | 2020-10-19 | Merge pull request #825 from nexusformat/fix_821_deprecate_error
[b6c904d](https://github.com/nexusformat/definitions/commit/b6c904d6620fa4dfe481ec93a5ae8cd0d3c8d953) | 2020-10-19 | Merge pull request #822 from nexusformat/fix-nxmx-spelling
[1b0773d](https://github.com/nexusformat/definitions/commit/1b0773d0e6f4751f80dcdcbf58c9244ba29c23fc) | 2020-10-19 | Merge pull request #813 from nexusformat/812-default-attribute
[f0a2595](https://github.com/nexusformat/definitions/commit/f0a2595340a70f95e3ec79f40fba57c0c0b5683d) | 2020-10-19 | fixes #831
[d7d25ad](https://github.com/nexusformat/definitions/commit/d7d25ad5f960e214adfd621886a39efa2c429f6d) | 2020-10-19 | DOC #830 CIF geom
[f4c2ef4](https://github.com/nexusformat/definitions/commit/f4c2ef48818597d83ecb699739530c02dc2fa744) | 2020-10-19 | DOC #830
[49bf7fd](https://github.com/nexusformat/definitions/commit/49bf7fd0aa943fc74354abd53c00f84982a516d8) | 2020-10-19 | DOC #830
[3f6ec0a](https://github.com/nexusformat/definitions/commit/3f6ec0a3fc1cef567517d8539a08b79393710c7a) | 2020-10-19 | Merge pull request #833 from nexusformat/830-prefer-CIF-geom
[d359473](https://github.com/nexusformat/definitions/commit/d3594739b2786feea6f6361077c8938287e9f875) | 2020-10-19 | fixes #829
[180b39a](https://github.com/nexusformat/definitions/commit/180b39a4a28d71b47ca2bd762471dd68cfd983e3) | 2020-10-19 | added new symbol dataRank 
[0f770e5](https://github.com/nexusformat/definitions/commit/0f770e59e1ff1426f3b4c3e614750b95d7781f67) | 2020-10-20 | MNT #826 NXdata
[34096e5](https://github.com/nexusformat/definitions/commit/34096e523ce69ff9d02dc8088e772f54e5e2ff92) | 2020-10-20 | MNT #826 typo
[0422d21](https://github.com/nexusformat/definitions/commit/0422d216201136abe1ff78298943ae4c94fc908a) | 2020-10-20 | git ignore
[8916657](https://github.com/nexusformat/definitions/commit/8916657309b74d56c1045f969fa28e049f921736) | 2020-10-20 | fixes #837
[ccfb9ec](https://github.com/nexusformat/definitions/commit/ccfb9ec25ee04bda3de70418f386a23dda42a190) | 2020-10-20 | Merge pull request #839 from nexusformat/837_NXmx-weights
[22d2a11](https://github.com/nexusformat/definitions/commit/22d2a11fb2c5fd667b286f738a12505df968920b) | 2020-10-20 | ENH #814
[09951a2](https://github.com/nexusformat/definitions/commit/09951a2eeb4b9e6341949c399126a664e0880b1e) | 2020-10-20 | Merge branch 'master' into 800-symbols_are_not_defined
[5f34f70](https://github.com/nexusformat/definitions/commit/5f34f7041f5eb4bd512c756eaa6b2a83453a7450) | 2020-10-20 | fixed capitalization of doc symbol strings, adjusted formatting of symbol table
[403b139](https://github.com/nexusformat/definitions/commit/403b139c1f9ab8bc942020fbb8598da2985ecce6) | 2020-10-20 | Merge remote-tracking branch 'origin/800-symbols_are_not_defined' into 800-symbols_are_not_defined
[5e4f5ca](https://github.com/nexusformat/definitions/commit/5e4f5ca8d66532edabeb38658ac0b58a2f96f49c) | 2020-10-20 | DOC #814
[4e679a5](https://github.com/nexusformat/definitions/commit/4e679a54057cfbaa37a400493dec57d57ce9ca9e) | 2020-10-20 | adjusted formatting required by Travis
[0b1396b](https://github.com/nexusformat/definitions/commit/0b1396b1a41207b4051c8b961f806f292cab9d64) | 2020-10-20 | changed symbol NE to nVars and corrected the wording of the doc string
[22a33c6](https://github.com/nexusformat/definitions/commit/22a33c639c595bd8a01e9628cd6b5c32be192054) | 2020-10-20 | fixes #841
[2adb052](https://github.com/nexusformat/definitions/commit/2adb052ff900094c7dfdc797ab9dc392102cb9d0) | 2020-10-20 | Merge pull request #840 from nexusformat/814-mask
[6b22df9](https://github.com/nexusformat/definitions/commit/6b22df916b3472a457bbdc8755594d8b0ea0cecc) | 2020-10-20 | fixes #600
[9dc32a1](https://github.com/nexusformat/definitions/commit/9dc32a138132d7a77c63ed7059a40359dab9cd9d) | 2020-10-20 | DOC #759
[9781e13](https://github.com/nexusformat/definitions/commit/9781e138a2d9d773db16c8966d00450fd8fcf683) | 2020-10-20 | Update URLs to correct destinations
[34836f6](https://github.com/nexusformat/definitions/commit/34836f6cb469f94f32eac010aa198fe0bba17141) | 2020-10-20 | fixes #768
[01225bb](https://github.com/nexusformat/definitions/commit/01225bb8c0224b6572a6c9a8f5700e0f9a5d50de) | 2020-10-20 | DOC #759
[8ce9698](https://github.com/nexusformat/definitions/commit/8ce9698d0467e548e7949759848d54925deb0143) | 2020-10-20 | fixes #794
[01eb3dc](https://github.com/nexusformat/definitions/commit/01eb3dcc2693b797591883075a4c650ca3f98265) | 2020-10-20 | DOC #829 typo
[7e933a3](https://github.com/nexusformat/definitions/commit/7e933a358fb34c2b82facb39b20d6cdda75bdf0b) | 2020-10-20 | MNT #829
[31dc66c](https://github.com/nexusformat/definitions/commit/31dc66c455cc55ea648d597c703178e0c82f56c6) | 2020-10-20 | DOC #829
[49e5514](https://github.com/nexusformat/definitions/commit/49e5514552502728d17f7a2d215b23bfaf80a251) | 2020-10-20 | Merge pull request #849 from nexusformat/794-mailinglist
[93f1012](https://github.com/nexusformat/definitions/commit/93f1012431c8bac4d4383afc7a2c380fdb330913) | 2020-10-20 | Merge pull request #846 from nexusformat/759-nxdl-doc-field
[bf95ffe](https://github.com/nexusformat/definitions/commit/bf95ffe9b27e8f60fe19238aca8631654feed50f) | 2020-10-20 | Merge pull request #799 from nexusformat/785-missing_dim_fields
[4f477c0](https://github.com/nexusformat/definitions/commit/4f477c087ddaca2656c94b3e4ec9bc03fee57b5f) | 2020-10-20 | create web_nxdl
[0631f25](https://github.com/nexusformat/definitions/commit/0631f25b2f78184d1ed2c1243931cbad2d303823) | 2020-10-20 | Merge pull request #847 from nexusformat/update-urls
[c987e6a](https://github.com/nexusformat/definitions/commit/c987e6ac4602165ca7996b3dc4c503388d4a87b9) | 2020-10-20 | Merge pull request #848 from nexusformat/768-clarify-tree-structure
[5586f08](https://github.com/nexusformat/definitions/commit/5586f083861ac5b0f9e3cda3970ae6c48ba929f1) | 2020-10-20 | create web_nxdl
[d030cc7](https://github.com/nexusformat/definitions/commit/d030cc76bf0d64aac867563564497693f0db0ca6) | 2020-10-20 | Merge branch 'master' of https://github.com/nexusformat/definitions
[8bac81e](https://github.com/nexusformat/definitions/commit/8bac81e0511a0b7a088bb95ffcd658cecfd5e754) | 2020-10-20 | Fix latex build for #828
[04efae9](https://github.com/nexusformat/definitions/commit/04efae9198a172decac443e7770ae68e2126a9dd) | 2020-10-20 | MNT #829
[0827eab](https://github.com/nexusformat/definitions/commit/0827eabda82fe4ad8fd7e386163459a2691f3a3b) | 2020-10-20 | Update design.rst
[e776f09](https://github.com/nexusformat/definitions/commit/e776f0925559abcdcfb0eed0adc1151df30ea389) | 2020-10-20 | MNT #671 new regexp
[cf11aa5](https://github.com/nexusformat/definitions/commit/cf11aa5dddc9ed7088a413d4ab90388875f5e469) | 2020-10-20 | MNT #671
[6404a8c](https://github.com/nexusformat/definitions/commit/6404a8ceb2124deb5656b9233e2af07bfbbf6c11) | 2020-10-20 | MNT #671
[1afe941](https://github.com/nexusformat/definitions/commit/1afe941a1e9d95522619e971ac23464b2b610675) | 2020-10-20 | Merge pull request #834 from nexusformat/829-rgb-et-al
[a10f83c](https://github.com/nexusformat/definitions/commit/a10f83cb90a1127ea2d581c4fef59d1ea831dc70) | 2020-10-25 | fixes #852
[91fdf3b](https://github.com/nexusformat/definitions/commit/91fdf3b7db7a73a01685b28d741fa8c07dc24857) | 2020-10-25 | DOC #852
[bf109e8](https://github.com/nexusformat/definitions/commit/bf109e81050bcc36bd53ecf7db1d17b989e2f118) | 2020-10-25 | DOC #852 by consequence
[d2288c9](https://github.com/nexusformat/definitions/commit/d2288c9e1ac561d604978252b744f80de8d7db38) | 2020-10-25 | Merge pull request #843 from nexusformat/841-target-attr
[a9c1f08](https://github.com/nexusformat/definitions/commit/a9c1f084aea70f2de9a88582c11fcf120caa0b61) | 2020-10-25 | Merge pull request #845 from nexusformat/600-target-value-suggestion
[8b7a7e1](https://github.com/nexusformat/definitions/commit/8b7a7e1a7db2184d82539fe9b3e917bb6e5b340b) | 2020-10-25 | DOC #851 note trivial case for one item
[32d9d86](https://github.com/nexusformat/definitions/commit/32d9d8614b2a5e15ccfc05ef9b74065023aedb18) | 2020-10-26 | Merge pull request #853 from nexusformat/851-axes-attribute
[5c76c39](https://github.com/nexusformat/definitions/commit/5c76c39549226fbd043d10066c09e5279d0629f5) | 2020-10-26 | DOC #671 per NIAC2020 discussion
[4a30c13](https://github.com/nexusformat/definitions/commit/4a30c1368868bb198f54cae9711d60c22d4dec2b) | 2020-10-26 | DOC #769 per NIAC2020 discussion
[a7f4b07](https://github.com/nexusformat/definitions/commit/a7f4b07538403c1819185d72a6a4f4e15ae8b9d5) | 2020-10-27 | Add _errors to NXreflections
[ec47b5e](https://github.com/nexusformat/definitions/commit/ec47b5ec45106f7da10076fd03401dc8186b281f) | 2020-11-03 | fixes #856
[67b1554](https://github.com/nexusformat/definitions/commit/67b1554cb9c79eb96496638e89b9ab0523cad5aa) | 2020-11-03 | Merge pull request #860 from nexusformat/856-deprecate-NXspecdata
[9d2141b](https://github.com/nexusformat/definitions/commit/9d2141b812f7d49ae252e49964a3265368658926) | 2020-11-03 | Merge pull request #671 from nexusformat/544-clarify-naming-convention
[054a22b](https://github.com/nexusformat/definitions/commit/054a22ba36a3867e89c7aca3f5cd3815c523be9a) | 2020-11-03 | Merge pull request #808 from nexusformat/769-reserved-prefixes
[a2a1ca9](https://github.com/nexusformat/definitions/commit/a2a1ca9dbe61d9d2f3db9c9d62c7b25621861904) | 2020-11-03 | Merge pull request #790 from nexusformat/789-creator_version
[98a25a5](https://github.com/nexusformat/definitions/commit/98a25a56f946183d228c2a6ffb934c75edf76cf9) | 2020-11-03 | Merge pull request #859 from nexusformat/nxreflections_errors_724
[b4982f6](https://github.com/nexusformat/definitions/commit/b4982f696368f200fb88e7a4a4fe6734c9baa785) | 2020-11-03 | Merge branch 'master' into 791-field-naming
[d95905f](https://github.com/nexusformat/definitions/commit/d95905fa82c2c75dafdf79ff62052722ed5b9122) | 2020-11-03 | DOC #809
[44192d9](https://github.com/nexusformat/definitions/commit/44192d9748641797e01bb19f69c3b549d3afb31b) | 2020-11-03 | DOC #809
[9a9adb6](https://github.com/nexusformat/definitions/commit/9a9adb6281068c18fb6bc9941315f2d6ba7279d7) | 2020-11-03 | Merge pull request #809 from nexusformat/791-field-naming
[cd44001](https://github.com/nexusformat/definitions/commit/cd44001bc6854b5f3803155d6e192d85cca11ec7) | 2020-11-03 | rename NE to nVars to better reflect what the symbol actually is
[3cf6449](https://github.com/nexusformat/definitions/commit/3cf64495d5737936157bc9552e45c1e6425b6913) | 2020-11-03 | fix formatting
[f6d2d3a](https://github.com/nexusformat/definitions/commit/f6d2d3aebd26cb6bce3dfd3f45a29d435e4099fb) | 2020-11-03 | more formatting (Travis)
[5300162](https://github.com/nexusformat/definitions/commit/53001624abb4fde404aae4af8e9a4fcb67887943) | 2020-11-03 | fix a typo
[8285acc](https://github.com/nexusformat/definitions/commit/8285acc5b22c3d1680eb4da36c1ca60d2b98d075) | 2020-11-04 | MNT #838 add version attribute
[3c251e7](https://github.com/nexusformat/definitions/commit/3c251e7c4f7c79930c5e609270192bbe83e9670a) | 2020-11-05 | more formatting required from Travis output
[3408284](https://github.com/nexusformat/definitions/commit/3408284b732903e4cf4c8c3ac84d4855abc0272c) | 2020-11-17 | MNT #867 setup CI
[139b6f4](https://github.com/nexusformat/definitions/commit/139b6f4c488986081d6af9ab46c6a7b634f6f0c5) | 2020-11-17 | MNT #867 tests run with python, not pytest
[78b5e1d](https://github.com/nexusformat/definitions/commit/78b5e1db6ff08895dc85c0cf60bc9df9f85e067a) | 2020-11-17 | BUG #867 typo
[3943f98](https://github.com/nexusformat/definitions/commit/3943f9861a18da12a6c87a1f21a8018c88912e5d) | 2020-11-19 | Some formatting and clarification of doc strings
[98ec396](https://github.com/nexusformat/definitions/commit/98ec396a24e06a589c8d896ff7ec906b6ce965b7) | 2020-11-19 | CI #868 per suggestion
[72238bd](https://github.com/nexusformat/definitions/commit/72238bd832b1d0be223d37954d45cdf16b0484c7) | 2020-11-19 | Capitalization
[4dfec37](https://github.com/nexusformat/definitions/commit/4dfec37225ec3f62b50deab4afa309c7bdf25941) | 2020-11-19 | CI #868 revert per outcome of test
[479e9fb](https://github.com/nexusformat/definitions/commit/479e9fba7b93da26b96107c96c30f1c5aaae13b6) | 2020-11-24 | Merge pull request #819 from nexusformat/800-symbols_are_not_defined
[5fdf5ea](https://github.com/nexusformat/definitions/commit/5fdf5eadfb9e0c3c8581369a60acdbaa753fdab0) | 2020-11-29 | Update NXDL version for 2020.10 release
[1ee405d](https://github.com/nexusformat/definitions/commit/1ee405d643324dbb773a2756e15fc5bc972b970f) | 2020-11-30 | Merge pull request #868 from nexusformat/867-CI-GithubActions
[12551ec](https://github.com/nexusformat/definitions/commit/12551ecc7f323024436983ba9855d491f3f8e46d) | 2020-12-08 | move start_time & end_time OUT of efficiency group
[d4a2ffe](https://github.com/nexusformat/definitions/commit/d4a2ffe3542cc248f927da3ed4e665e6e3bd74a7) | 2020-12-08 | MNT #866
[9012c49](https://github.com/nexusformat/definitions/commit/9012c49d215d1d22bdbbb0b4b5d9f3c6153a1926) | 2020-12-08 | DOC #866
[8296b75](https://github.com/nexusformat/definitions/commit/8296b75f5a805863e0bf97aa62d7bb17415d16f3) | 2020-12-08 | Update NXdetector.nxdl.xml
[7371d66](https://github.com/nexusformat/definitions/commit/7371d66036ee8e7e13c70cdc2bc2c33202bfc49a) | 2020-12-08 | Update NXdetector.nxdl.xml
[1f3491b](https://github.com/nexusformat/definitions/commit/1f3491b886243178276c8642c00025352540769a) | 2020-12-08 | Add entry_identifier_uuid to NXentry
[fa2d442](https://github.com/nexusformat/definitions/commit/fa2d44223607b9ff8a4e2bd2ce22040b0072e46d) | 2020-12-08 | Add BLUESKY_ as a reserved prefix
[0649b8a](https://github.com/nexusformat/definitions/commit/0649b8a45f943688491f77bd24300b3a582e6276) | 2020-12-08 | Update datarules.rst
