---
layout: page
permalink: /Fetal_MRI/
title: Fetal MRI Processing Tools
show-avatar: true
display_categories: [work]
---

Finding it hard to navigate the blooming field of fetal (and neonatal) brain MRI research, I summarize here some very useful tools for performing data processing and analysis.

<table>
<tr> <th>  Software/Tool name   </th>
<th>  <img width=80/>  Tasks <img width=80/>  </th>
<th> Data type  </th>
<th> Link   </th>
</tr>

 <tr>
  <td colspan="4"> <img width=200/> <b>Visualization and edition 👀</b> <img width=200/> </td>
 </tr>
      
<tr style="border-top:3px solid #2b6777;">
<td>ITK Snap</td>    
<td>MRI visualization and segmentation</td>
<td>Multiple formats, e.g. nifti, DICOM... </td>
<td> <a href="http://www.itksnap.org/pmwiki/pmwiki.php"> <i class="fas fa-link"></i></a> </td>
</tr>

<tr>
<td>Kitware Glance</td>    
<td>Web application for object visualization</td>
<td>Multiple formats, e.g. .vtk, .vtp... </td>
<td> <a href="https://kitware.github.io/glance/app/"> <i class="fas fa-link"></i></a> </td>
</tr>

   
<tr>
<td>MRICron</td>    
<td>MRI visualization & DICOM to Nifti conversion</td>
<td>Multiple formats, e.g. nifti, DICOM...</td>
<td> <a href="https://www.nitrc.org/projects/mricron"> <i class="fas fa-link"></i></a></td>
</tr>
   
<tr>
<td>Freeview</td>    
<td>(Included in Freesurfer) MRI and surface visualisation</td>
<td>Multiple formats</td>
<td> <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/FsTutorial/OutputData_freeview"> <i class="fas fa-link"></i></a>  </td>
</tr>
      
<tr>
<td>Paraview</td>    
<td>Objects visualization and edition (images, meshes, glyphs...)</td>
<td>Multiple formats, e.g. .vtk, .vtp...</td>
<td> <a href="https://www.paraview.org/"> <i class="fas fa-link"></i></a>  </td>
</tr>

<tr>
<td>Slicer 3D</td>    
<td>Images visualization, edition and segmentation </td>
<td>.nii</td>
<td> <a href="https://www.slicer.org/"> <i class="fas fa-link"></i></a>  </td>
</tr>

<tr>
<td>MeshLab</td>    
<td>A comprehensive tool for editing meshes</td>
<td>.ply, .stl</td>
<td> <a href="https://www.meshlab.net/"> <i class="fas fa-link"></i></a>  </td>
</tr>

<tr style="border-top:3px solid #2b6777;">
  <td colspan="4"> <img width=200/> <b>Quality ⭐</b> <img width=200/> </td>
 </tr>

<tr style="border-top:3px solid #2b6777;">
<td>fetal-brain-assessment</td>    
<td>Fetal MRI Quality Assessment</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/FNNDSC/pl-fetal-brain-assessment"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>FetMRQC</td>    
<td>Fetal MRI quality assessment and control</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/medical-image-analysis-laboratory/fetal_brain_qc"> <i class="fas fa-link"></i></a>   </td>
</tr>



<tr style="border-top:3px solid #2b6777;">
  <td colspan="4"> <img width=200/> <b>Volume reconstruction 🧊</b> <img width=200/> </td>
 </tr>
   
<tr style="border-top:3px solid #2b6777;">
<td>NiftyMIC</td>    
<td>Brain extraction, super-resolution brain volume reconstruction, reorientation in standard radiological anatomical planes</td>
<td>Fetal MRI</td>
<td>  <a href="https://github.com/gift-surg/NiftyMIC"> <i class="fas fa-link"></i></a> </td>
</tr>
   
<tr>
<td>MIAL SRTK</td>    
<td>Brain extraction, super-resolution brain volume reconstruction, reorientation in standard radiological anatomical planes</td>
<td>Fetal MRI</td>
<td> <a href="https://mialsrtk.readthedocs.io/en/latest"> <i class="fas fa-link"></i></a>  </td>
</tr>
   
<tr>
<td> SVRTK</td>    
<td>Super-resolution volume reconstruction (including brain, body, heart, and placenta) </td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/SVRTK/SVRTK"> <i class="fas fa-link"></i></a>  </td>
</tr>

<tr>
<td>BTK</td>    
<td>Super-resolution brain volume reconstruction, brain reorientation</td>
<td>Fetal MRI</td>
<td> <a href="https://www.nitrc.org/projects/btk"> <i class="fas fa-link"></i></a>   </td>
</tr>
   
<tr>
<td>PVR</td>    
<td>Super-resolution brain volume reconstruction</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/bkainz/fetalReconstruction"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>NeSVor</td>    
<td>Super-resolution brain volume reconstruction</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/daviddmc/NeSVoR"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr style="border-top:3px solid #2b6777;">
  <td colspan="4"> <img width=200/> <b>Brain segmentation ✂️</b> <img width=200/> </td>
 </tr>

<tr style="border-top:3px solid #2b6777;">
<td>MONAIfbs</td>    
<td>Fetal brain extraction</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/gift-surg/MONAIfbs"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>Fetal brain seg</td>    
<td>Fetal brain extraction</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/gift-surg/fetal_brain_seg"> <i class="fas fa-link"></i></a>   </td>
</tr>


<tr>
<td>Trustworthy AI</td>    
<td>Fetal brain segmentation</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/LucasFidon/trustworthy-ai-fetal-brain-segmentation"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>CasReg</td>    
<td>Fetal brain segmentation</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/valbcn/casreg"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>Uncertainty-Guided Interactive Refinement for Segmentation</td>    
<td>Fetal brain segmentation</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/HiLab-git/UGIR"> <i class="fas fa-link"></i></a>   </td>
</tr>


<tr>
<td>FetalCPseg</td>    
<td>Cortical plate segmentation</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/wulalago/FetalCPSeg"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>Fetal MRI segmentation</td>    
<td>Cortical plate segmentation</td>
<td>Fetal MRI</td>
<td> <a href="https://github.com/afetit/fetal-mri-segmentation"> <i class="fas fa-link"></i></a>   </td>
</tr>

<tr>
<td>Brainbox</td>    
<td>Collaborative manual segmentation</td>
<td>Any brain MRI</td>
<td> <a href="https://brainbox.pasteur.fr/"> <i class="fas fa-link"></i></a>   </td>
</tr>


<tr style="border-top:3px solid #2b6777;">
  <td colspan="4"> <img width=200/> <b>Cortical surface extraction 🧠</b> <img width=200/> </td>
 </tr>

<tr style="border-top:3px solid #2b6777;">
<td>dHCP structural pipeline</td>    
<td>Structural analysis including segmentation and cortical surface extraction</td>
<td>Neonatal brain MRI (T1 & T2)</td>
<td> <a href="https://github.com/BioMedIA/dhcp-structural-pipeline"> <i class="fas fa-link"></i></a>  </td>
</tr>
   
<tr>
<td>Perinatal pipeline</td>    
<td>Built on the dHCP pipeline. Super-resolution reconstruction, tissue segmentation </td>
<td>Fetal and neonatal brain MRI (T1 & T2)</td>
<td> <a href="https://github.com/urrand/perinatal-pipeline"> <i class="fas fa-link"></i></a>  </td>
</tr>
   
<tr>
<td>M-CRIBS pipeline</td>    
<td>Freesurfer-like pipeline for tissue segmentation and cortical surface extraction</td>
<td>Neonatal brain MRI (T1 & T2)</td>
<td> <a href="https://github.com/DevelopmentalImagingMCRI/MCRIBS"> <i class="fas fa-link"></i></a>  </td>
</tr>
   
<tr>
<td>Infant FreeSurfer</td>    
<td>Segmentation and surface extraction</td>
<td>T1 infant MRI</td>
<td> <a href="https://surfer.nmr.mgh.harvard.edu/fswiki/infantFS"> <i class="fas fa-link"></i></a>  </td>
</tr>

<tr>
<td>MIRTK</td>    
<td>Segmentation and surface extraction</td>
<td>T1 adult and neonatal MRI</td>
<td> <a href="http://mirtk.github.io/"> <i class="fas fa-link"></i></a>  </td>
</tr>  

<tr style="border-top:3px solid #2b6777;">
  <td colspan="4"> <img width=200/> <b> Analysis</b> <img width=200/> </td>
 </tr>

<tr style="border-top:3px solid #2b6777;">
<td>structural-pipeline-measures</td>    
<td> Volume and cortical surface measurements</td>
<td>Neonatal brain MRI (T1 & T2)</td>
<td> <a href="https://github.com/amakropoulos/structural-pipeline-measures"> <i class="fas fa-link"></i></a>  </td>
</tr>

<tr>
<td>EBGTrack</td>    
<td>Subject management, processing pipelines, morphological feature extraction and growth trajectory analysis across cohorts</td>
<td>Fetal and neonatal brain MRI</td>
<td> <a href="https://github.com/AOU-Meyer-IRCCS/EBGTrack"> <i class="fas fa-link"></i></a>  </td>
</tr>

 </table>
