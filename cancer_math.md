====== Cancer math project ======

Status: in development, February, 2013.
===== Abstract =====

Math helps. This project is dedicated for problems handled by math and software which arise while cancer treatment. The journey of math support starts from interpretation and filtering of tomography data, followed by multiple tasks of screening and visualization, distance-area-volume estimation, optimization of parameters for gamma-knives, modeling and prototyping.

===== Overview =====

Materials below are structured in context of that or another processing layer. There are next layers of data processing:
  - Data gathering (mechanics, energy selection, geometry defined by scanner maker)
  - Reconstruction (by measured discreet data, scalable raster model reconstructed)
  - Filtering (noise, smoothing, contrast)
  - Post-reconstruction processing: anti-artifact methods (more advanced filtering) and image normalization (rotation, scaling)
  - Volumetric modeling and visualization
  - Segmentation and vectorization (subparts selection, contours selection)
  - Estimation of distances, area, volume
  - Optimization of trajectories of gamma-rays
  - Tumor growth prediction

===== Data gathering =====

Scanners. The devices are different. They are eyes of computers. Some of them allows to see what human eye sees (3D-scanners), some of them gather data of object shape, another ones may gather color data as well. Another devices allows to see deeper (4D/5D scanners like ultrasound, MRI and CT) and named as tomography (sometimes internal vision (intervision)). 

The ways how the devices gather information about objects are so different and demonstrate how far and how smart could be engineer idea: active and passive, different geometries of measurements, homemade and industrial etc.((http://en.wikipedia.org/wiki/3D_scanner))

We would concentrate our attention on MRI and CT scanners. The devices are gathering information in slices ("tomos" means slice from Greek). And at each section scanner does finite number of measurements that allows then to build an image of the slice.

The colors at this image are basically linked to density of a tissue. Hounsfield scale defines density of water as 0 Hounsfield unit (HU), density of air as -1000 HU, muscles - +40 HU, bones - +400 HU.((http://en.wikipedia.org/wiki/Hounsfield_scale)).

Geometry of measurements could be different: some scanners take measurements by circle trajectory , another ones - by fan, some devices are linear.(([[#Simulators]])).

As you may see the first task that occurs is reconstruction of solid image from such a discrete measurements.

===== Reconstruction =====

Algorithms work with discreet data. The same story is with visualization of images. It is common way to distribute images as 2D-arrays of pixels. 2D-array is a discreet grid of a picture human eye could see. This representation has height and width, representing number of rows and columns in the grid. Thus the grid is rectangular.

Getting rectangular grid for intervision images is not practical, mentioning that millions and billions of measurements are required. For tomography imaging W x H x S measurements of energy change are required. Mentioning that width and height would start from 128 x 128 to 1024 x 1024 voxels and say that slices width could be from 1 mm to 10 cm and average body length is near 170 cm, then we see that entire body scan requires from 2.780M to 1.170B of measurements.

Thus measurement speed optimization takes part at every step of intervision. It starts from mechanics and selection of the grid of measurements.

The grids are different starting from a 2D-schemas like circle, fan, combined circle and fan, projected to a line or arc and ending by 3D-schemas like sphere and cone.

Back-projection by Fourier transform etc.

===== Volumetric Images =====
Pixel is a unit of a flat image. Voxel (volume pixel or volumetric picture element) is one for volumetric images:
<jsmath>
\{ color_{i,j,k}  \}, i = \overline{1..x}, j = \overline{1..y},k = \overline{1..z}
</jsmath>

===== Rotating Images =====
  - Rotate 2D image by given center and angle
  - Rotate volumetric image by given center and angles
===== Symmetry of Images =====
  - Find center and angle maximizing symmetry of the image 
  - Find center and angles maximizing symmetry of the volume
===== Filtering =====

Next stage is filtering and removing of artifacts.

===== Post-processing =====

Next stage is filtering and removing of artifacts.


===== Volumetric modeling and visualization =====

 At this point we are getting a set of slices that describe patient. However it is not convenient for some purposes to look at flat images, so number of application layer tasks arise. Such as 3D/4D/5D modeling and further visualization of the models, search for anomalies (tumors), auto selection of tumors and auto-segmentation, anatomical lengths measurement, tumor/organ area ration calculation, tumor/organ volume ratio calculation etc.

===== Segmentation and vectorization =====
===== Estimation of distances, area, volume ===== 

===== Optimization of trajectories of gamma-rays ===== 
When patient model is reconstructed, and tumor is located. One of possible applications is gamma-knives ((http://en.wikipedia.org/wiki/Gamma_knife)). Quite important is to find optimal ratio between accuracy of treatment and radiation which a patient gets (([[http://www.livescience.com/technology/080222-bts-polyak.html|Using Abstract Math to Treat Cancer]])).


===== A Tumor Growth Prediction =====

Math models for tumor grow prediction. That's pretty actual - see two links at press.

Perfect system. It takes data in DICOM/Analyze format (set of flat images). Searches for anomalies. Segments tumor and not tumor. Outlines contour.

Allows to setup parameters of growth. Shows it.

Correctness. Compares modeled growth with actual growth.
===== Risk Factors =====

  * [[How to avoid brain tumors]]
  * [[http://www.ncbi.nlm.nih.gov/pubmedhealth/PMH0002267/|Causes, incidence, and risk factors]]
====== Links ======

  - http://myais.fsktm.um.edu.my/3165/
  - [[http://thebrainobservatory.ucsd.edu/|H.M. brain was cut on 2401 slices]]
  - http://www.ajnr.org./cgi/content/full/23/3/356
  - [[http://jco.ascopubs.org/cgi/content/full/19/2/551|Comparison of Diameter and Perimeter Methods for Tumor Volume Calculation]]
  - [[http://www.isita-org.com/jass/Contents/2009%20vol87/PDF/On-Line_bassa/JASs2009_05_Keller.pdf|Measurement of brain volume using MRI:software, techniques, choices and  prerequisites,Simon S. Keller and Neil Roberts]]
  - [[http://www.slaney.org/pct/pct-toc.html|A. C. Kak and Malcolm Slaney, Principles of Computerized Tomographic Imaging, IEEE Press, 1988]]
  - [[http://www.ifp.uiuc.edu/~yoram/publist.html|Publications of Yoram Bresler]]
  - [[http://www.cs.sunysb.edu/~vislab/papers/SPIE-MedImg07.pdf|Hardware acceleration vs. algorithmic acceleration: Can GPU-based processing beat complexity optimization for CT?]]
  - [[http://www.otm.illinois.edu/node/26|New and fast method of reconstruction]]
  - [[http://dmfr.birjournals.org/cgi/content/full/36/4/192|Cone beam CT and conventional tomography for the detection of morphological temporomandibular joint changes]]
  - [[http://www.cda-adc.ca/jcda/vol-72/issue-1/75.pdf | Clinical Applications of Cone-Beam Computed Tomography in Dental Practice]]
  - [[http://www.impactscan.org/slides/impactcourse/artefacts/|Understanding Imaging Performance (3): Artefacts, David Platten, 2005]]
  - http://www.mrineonatalbrain.com/ch04-11.php#cont-9
  - http://annonc.oxfordjournals.org/content/early/2010/05/05/annonc.mdq213.abstract
  - http://www.jstor.org/pss/3580266
  - http://www.mni.mcgill.ca/frontpage/
  - http://groups.eortc.be/brain/html/publ.html
  - [[http://webdocs.cs.ualberta.ca/~btap/links.php#tumour%20growth%20models|Brain Tumour Analysis Project]]
  - http://www.pathology.washington.edu/research/labs/swanson/index.php
  - Приставка П. О. Поліноміальні сплайни при обробці даних. – Д.:  ДГУ, 2004. – 41-48
  - Cтаття “Масштабування цифрових зображень”, П.О.Приставка, 17с., 2006  рік
  - Стаття “Низькочастотні, високочастотні та контрастні фільтри”, П.О.Приставка, 11с., 2006  рік 
  - [[http://www.nervenet.org/netpapers/rosen/Cav90/Caval.html|BRAIN VOLUME ESTIMATION FROM SERIAL SECTION MEASUREMENTS: A COMPARISON OF METHODOLOGIES, Glenn D. Rosen & Jason D. Harry]]
  - [[http://www.springerlink.com/content/x76445n1624022l6/|3D Medical Image Visualization and Volume Estimation of Pathology Zones , Katrina Krechetova, A. Glaz and A. Platkajis]]
  - [[http://jaqm.ro/issues/volume-4,issue-4/pdfs/feldman_goldwasser_mark_schwartz_orion.pdf|A MATHEMATICAL MODEL FOR TUMOR VOLUME EVALUATION USING TWO-DIMENSIONS, John P. FELDMAN, Ron GOLDWASSER, Journal of Applied Quantative Methods Vol. 4 No 4, Winter 2009]]
  - [[http://www.siue.edu/~uledzew/papers/pprLeuven.pdf|Minimizing Tumor Volume for a Mathematical Model of Anti-Angiogenesis with Linear Pharmacokinetics, Urszula Ledzewicz, Helmut Maurer, and Heinz Schattler]]
  - [[http://www.springerlink.com/content/e162116418l75840/| Just a link: Interactive determination of the parameters of mathematical models used for planning of radiation therapy of malignant tumors. Part 1. mathematical models for calculating the tolerant doses, adequate doses, and the probability of post-radiation complications in normal organs and tissues, L. Ya. Klepper, September 1999]] 

===== Post-processing =====
  - [[http://www.cs.tut.fi/~lasip/|Local Approximations in Signal and Image Processing]]
  - [[http://casilab.med.unc.edu/pdfs/Lorenzen_MedIA_paper_2002.pdf|Structural and radiometric asymmetry in brain images]]
  - [[http://www.springerlink.com/content/t0r142q257g4266p/fulltext.pdf?page=1|External reference markers for the correction of head rotation in brain single-photon emission tomography]]


===== Segmentation =====
  - [[http://casilab.med.unc.edu/Casilab_Research2.htm|Brain Tumor Segmentation]]
  - [[http://www.cs.ubc.ca/~schmidtm/bts.html|Automatic Brain Tumor and Edema Recognition and Segmentation in MRI]]
  - [[http://webdocs.cs.ualberta.ca/~dana/Research/mri.htm|Brain tumor segmentation]]
  - [[http://www.dam.brown.edu/people/eitans/publications/jcorso_TMI_braintumor_FINAL.pdf|Efficient Multilevel Brain Tumor Segmentation with Integrated Bayesian Model Classification]]
  - [[http://radiology.rsna.org/content/218/2/586.full.pdf|Automated Segmentation of MR Images of Brain Tumors1]]
  - [[http://webdocs.cs.ualberta.ca/~dana/Papers/09SPIE_karteek.pdf|3D variational brain tumor segmentation on a clustered feature set]]

===== Vectorization =====
  - [[http://www.cs.ucla.edu/~dt/papers/ijcv88/ijcv88.pdf|Snakes: Active Contours Models, 1987]]
  - [[http://www.markschulze.net/snakes/|Active Contours (Snakes), A demonstration using Java, 1996-2003]]
  - [[http://www.cse.unr.edu/~bebis/CS791E/Notes/DeformableContours.pdf|Deformable/Active Contours (or Snakes)]]
  - [[http://www.cc.gatech.edu/classes/cs7322_97_spring/participants/Sumner/discussions/snakes.html|Active Contour Models: Snakes]]
  - [[http://www.iacl.ece.jhu.edu/static/gvf/|Active Contours, Deformable Models, and Gradient Vector Flow]]
  - [[http://homepages.inf.ed.ac.uk/cgi/rbf/CVONLINE/entries.pl?TAG709|CVonline: Snakes, Active Contours]]
  - [[ftp://ftp.diku.dk/diku/image/publications/nikolas.070901.pdf|A Comparative Study of Active Contour Snakes]]
  - [[http://www.cs.sfu.ca/~stella/papers/blairthesis/main/node28.html|Active Contour Models (``Snakes'')]]

===== Artificially Created Organs =====
  - [[http://organprint.missouri.edu/www/PDF/HowToPrintOrgan-slides.pdf|How to print organ]]
  - [[http://abcnews.go.com/Technology/story?id=1603783&page=1|Press: 'Organ Printing' Could Drastically Change Medicine, By JONATHAN SILVERSTEIN, Feb. 10, 2006]]
  - [[http://hplusmagazine.com/2010/03/23/print-your-own-designer-organs/|Press: Print Your Own Designer Organs, Surfdaddy Orca, March 23, 2010]]
===== Another Applications of Tomography =====
  - [[http://www.cirm.univ-mrs.fr/EMIS/journals/SMZ/2001/05/1094.pdf|Лаврентьев М. М. Математические задачи томографии и гиперболические отображения]]
  - [[http://ysa.ifmo.ru/data/publications/BOOK007/paper001.pdf|Гуров И.П. оптическая когерентная томография: принципы, проблемы и перспективы]]
  - [[http://a-server.math.nsc.ru/IPP/CT/ct_main.htm|Рентгеновская компьютерная томография. Преобразование Радона, лучевое преобразование (2D, 3D). Геотомография. Акустическая томография. Томография плазмы.]]
  - [[http://itso.ru/GEOTOMO/paper_seg99/index.html|Seismic tomography technique for diamond pipes prospecting]]
  - Наттерер Ф. Математические аспекты компьютерной томографии. М.: Мир, 1990.
  - Пикалов В.В., Преображенский Н.Г. Реконструктивная томография в газодинамике и физике плазмы. Новосибирск: Наука, 1987.


===== Data Formats =====
  - [[http://DICOM.nema.org|DICOM]]
  - [[http://eeg.sourceforge.net/ANALYZE75.pdf|Analyze 7.5]]
  - [[http://www.grahamwideman.com/gw/brain/analyze/formatdoc.htm|Analyze]]
  - [[http://www.colin-studholme.net/software/rview/rvmanual/fileform.html|Volumetric Medical Image File Format Support]]

===== Wikipedia =====
  - http://en.wikipedia.org/tomography
  - http://en.wikipedia.org/wiki/Computed_tomography#Windowing
  - http://en.wikipedia.org/wiki/Hounsfield_units
  - http://uk.wikipedia.org/wiki/OpenGL
  - http://ru.wikipedia.org/wiki/%D0%9A%D1%80%D0%B0%D0%BD%D0%B8%D0%BE%D0%BC%D0%B5%D1%82%D1%80%D0%B8%D1%87%D0%B5%D1%81%D0%BA%D0%B8%D0%B5_%D1%82%D0%BE%D1%87%D0%BA%D0%B8
  - [[http://en.wikipedia.org/wiki/Marching_cubes|Marching cubes - Wikipedia, the free encyclopedia]]
  - http://en.wikipedia.org/wiki/List_of_neuroimaging_software
  - http://en.wikipedia.org/wiki/Active_contour_model


===== Press =====
  - [[http://www.forbes.com/forbes/2010/0315/opinions-health-cancer-larry-norton-ideas-opinions.html|The Mathematics of Cancer]]
  - [[http://sciencecareers.sciencemag.org/career_magazine/previous_issues/articles/2010_08_13/caredit.a1000078|Scientist's Work Bridges Math and Cancer]]
  - http://www.nytimes.com/2009/12/11/health/research/11bone.html?hpw
  - http://www.nytimes.com/2009/12/15/health/research/15risk.html
  - http://www.nytimes.com/2009/10/21/health/21cancer.html
  - http://www.bbc.co.uk/worldservice/news/2010/02/100204_vegetative_state.shtml
  - http://health.nytimes.com/health/guides/disease/breast-cancer/overview.html
  - http://jnci.oxfordjournals.org/content/92/9/685.full#F1
  - http://well.blogs.nytimes.com/2010/09/27/simplifying-the-decision-for-a-prostate-screening/?ref=health
  - [[http://www.nytimes.com/2009/10/27/health/27canc.html?_r=3&nl=health&emc=healthupdateema1|Cancers Can Vanish Without Treatment, but How?]]
  - [[http://health.usnews.com/health-news/family-health/cancer/articles/2008/12/16/radiation-plus-hormone-therapy-cuts-prostate|Radiation Plus Hormone Therapy Cuts Prostate Cancer Deaths]]
  - [[http://edition.cnn.com/2008/HEALTH/12/15/healthmag.alternate.mammo.mri/|Alternating mammograms, MRIs may be best for high-risk women]]
  - [[http://www.bloomberg.com/apps/news?pid=newsarchive&sid=a.mJEI7sBUxc&refer=germany|Colonoscopies Prevent Fewer Cancer Deaths Than Thought in Study]]
  - [[http://www.leeds.ac.uk/news/article/2149/new_approach_to_cancer_vaccines_proves_successful_in_early_studies|Approach to cancer vaccines proves successful in early studies, University of Leeds Jun 19, 2011]]
  - [[http://nfcr.org/index.php?option=com_content&view=article&id=211%3Alaurence-jn-cooper-md-phd&catid=48%3Afellows&Itemid=43|Laurence J.N. Cooper, M.D., Ph.D.]]
  - [[http://www.nfcr.org/index.php/cancer-information/412-what-causes-cancer-genes-vs-environment | What Causes Cancer? Genes vs. Environment ]]
  - [[http://www.bloomberg.com/news/2012-05-21/prostate-cancer-test-not-worth-risk-advisory-panel-says.html|Prostate-Cancer Test Not Worth Risk, Advisory Panel Says, May 21, 2012, Bloomberg]]
  - [[http://www.bbc.com/future/story/20120621-printing-a-human-kidney|Printing a human kidney, June 22, 2012, BBC]]
===== Software =====
  - URL: http://www.medical-image-processing.info/MVE
  - URL: http://ablesw.com/3d-doctor/
  - URL: http://www.sph.sc.edu/comd/rorden/mricro.html

===== Tumor Growth Prediction =====
  - http://webdocs.cs.ualberta.ca/~btap/CAI06/patterns.html
  - http://neurosurgery.mgh.harvard.edu/abta/primer.htm
  - http://eprints.utm.my/10148/
  - http://radiology.rsna.org/content/212/3/811.full

===== CT/MRI Data =====
  - [[http://pubimage.hcuge.ch:8080/|4D and 5D DICOM samples: prostate cancer, brain, skull, skeleton, heart, knee...]]
  - [[http://webscripts.softpedia.com/script/Scientific-Engineering-Ruby/Medical/DICOM-Example-Files-34432.html| Brain sample]]
  - [[ftp://ftp.erl.wustl.edu/pub/dicom/images/version3/|DICOM 3D-data]]
  - [[http://www.mve.info/Download/index.htm|Colon, thorax, corpus]]
  - [[http://brainmaps.org/|Brain atlas]]
  - [[http://www.cyceron.fr/web/a_brain_atlas_for_healthy_elderly.html|Cyceron: Brain atlas]]

===== Simulators =====
  - [[http://www.edumedia-sciences.com/en/a548-ct-scan|Video of MRI process]]
  - [[http://ctsim.org/download|CT-Scanner simulator, with interactive illustrations]]
  - [[http://www.jemris.org/|MRI Simulator]]
  - [[http://www.drcmr.dk/BlochSimulator/|Bloch Simulator]]
  - [[http://vam.anest.ufl.edu/simulations/simulationportfolio.php|Not directly cancer related, set of interesting simulators]]

===== Editing Formulas =====
  - [[http://www.dokuwiki.org/plugin:jsmath|How to add formulas to this wiki, jsmath plugin]]
  - [[http://www.codecogs.com/latex/eqneditor.php]]

===== Cancer Statistics =====
  - [[http://seer.cancer.gov/csr/1975_2007/|SEER Cancer Statistics Review 1975-2007]]
  - [[http://www.cancer.org/Research/CancerFactsFigures/CancerFactsFigures/cancer-facts-and-figures-2010|Cancer Facts & Figures 2010]]
  - [[http://www.healthinsite.gov.au/content/external/page.cfm?ObjID=5CAD0777-EFBD-5766-082F7FE0FCC6BB82|Cancer in Australia: an overview, 2008]]
  - [[http://www.lahey.org/Departments_and_Locations/Departments/Brain_Tumor_Clinic/Brain_Tumor_Overview.aspx|Brain tumors classification]]
  - [[http://www.fda.gov/MedicalDevices/DeviceRegulationandGuidance/GuidanceDocuments/default.htm#_Toc517237930|FDA]]

===== Miscellaneous ===== 
  - [[http://mathcancer.org/|Macklin Math Cancer Lab]]
  - [[http://www.mrineonatalbrain.com/ch04-11.php|MRI of the Neonatal Brain - Mary A Rutherford]]
  - [[http://web2.uwindsor.ca/courses/physics/high_schools/2006/Medical_Imaging/mri.html|MRI]]
  - [[http://www.esrf.eu/UsersAndScience/Publications/Highlights/2001/applied/APPL3.html|Industrial Microtomography Applications at ID19]]
  - [[http://www.ittvis.com/|IDL Medical]]
  - [[http://www.elsevier.com/wps/find/journaldescription.cws_home/620983/description#description|Medical Image Analysis]]
  - [[http://mayoresearch.mayo.edu/robb_lab/analyze.cfm|Analyze]]
  - [[http://www.biomedcentral.com/info/authors/reasons|Reasons to submit your research to BioMed Central's journals]]
  - [[http://f1000.com/|Post publication peer review]]
  - [[http://ivt.sourceforge.net/index.html|Integrated Vision Toolkit]]

===== 3D-Printing =====
  - [[http://www.3ders.org/3d-printing-basics.html|3D Printing Basics]]



===== Conferences ===== 
  - [[http://www.ipmi-conference.org/|Information Processing in Medical Imaging]]

