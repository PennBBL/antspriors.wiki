Welcome to the antspriors wiki!

Algorithm (0.0.23): TO DO (http://www.ncbi.nlm.nih.gov/pubmed/20851191, http://www.ncbi.nlm.nih.gov/pubmed/19818860)

Version tracking:

0.0.1 >>> \
Call: `antsMultivariateTemplateConstruction.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -c 2 -j 2 ${OutDir}/tmp_subjlist.csv`

0.0.2 >>> \
Call: `antsMultivariateTemplateConstruction.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -i 10 -r 1 -c 2 -j 2 -y 0 ${OutDir}/tmp_subjlist.csv`

0.0.3 - 0.0.6 >>> \
Call: `antsMultivariateTemplateConstruction.sh -d 3 -o "${OutDir}/${projectName}Template_" -r 1 -n 0 -m 40x60x30 -i 5 -y 0 -c 2 -j 2 ${OutDir}/tmp_subjlist.csv`

0.0.7 >>> \
Call: `antsMultivariateTemplateConstruction.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -m 40x60x30 -i 5 -c 0 -z ${InDir}/MNI-1x1x1Head.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.8 >>> \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -m 40x60x30 -i 5 -c 0 -z ${InDir}/MNI-1x1x1Head.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.9 >>> Utilize ants_generate_iterations.py \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -i 5 -c 0 -q 500x500x500x500x500x500x500x500x500x500x500x500x500x225x75x25,1e-6,10 -f 6x6x6x6x6x6x6x6x6x6x6x5x4x3x2x1 -s 6.781290764178728x6.355742375591618x5.930066746813941x5.5042343571715975x5.078205771322212x4.651927085986457x4.225322606736783x3.798282560433022x3.370641399941647x2.942137020149432x2.5123277660148595x2.0804050381276458x1.6447045940431997x1.2011224087864498x0.735534255037358x0.0mm -z ${InDir}/MNI-1x1x1Head.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.10-0.0.11 >>> Utilize ants_generate_iterations.py and set up parallel computation \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -i 5 -c 2 -j 10 -q 500x500x500x500x500x500x500x500x500x500x500x500x500x225x75x25,1e-6,10 -f 6x6x6x6x6x6x6x6x6x6x6x5x4x3x2x1 -s 6.781290764178728x6.355742375591618x5.930066746813941x5.5042343571715975x5.078205771322212x4.651927085986457x4.225322606736783x3.798282560433022x3.370641399941647x2.942137020149432x2.5123277660148595x2.0804050381276458x1.6447045940431997x1.2011224087864498x0.735534255037358x0.0mm -z ${InDir}/MNI-1x1x1Head.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.12 >>> Utilize ants_generate_iterations.py, set up parallel computation, reduce the step size and reduce the CC radius \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -i 5 -c 2 -j 10 -g .15 -m CC[ 3 ] -q 500x500x500x500x500x500x500x500x500x500x500x500x500x225x75x25,1e-6,10 -f 6x6x6x6x6x6x6x6x6x6x6x5x4x3x2x1 -s 6.781290764178728x6.355742375591618x5.930066746813941x5.5042343571715975x5.078205771322212x4.651927085986457x4.225322606736783x3.798282560433022x3.370641399941647x2.942137020149432x2.5123277660148595x2.0804050381276458x1.6447045940431997x1.2011224087864498x0.735534255037358x0.0mm -z ${InDir}/MNI-1x1x1Head.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.13 >>> Utilize ants_generate_iterations.py, set up parallel computation, reduce the step size and reduce the CC radius \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" -n 0 -i 5 -c 2 -j 10 -g .15 -m CC[3] -q 500x500x500x500x500x500x500x500x500x500x500x500x500x225x75x25,1e-6,10 -f 6x6x6x6x6x6x6x6x6x6x6x5x4x3x2x1 -s 6.781290764178728x6.355742375591618x5.930066746813941x5.5042343571715975x5.078205771322212x4.651927085986457x4.225322606736783x3.798282560433022x3.370641399941647x2.942137020149432x2.5123277660148595x2.0804050381276458x1.6447045940431997x1.2011224087864498x0.735534255037358x0.0mm -z ${InDir}/MNI-1x1x1Head.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.14 >>> Utilize ants_generate_iterations.py, set up parallel computation, reduce the step size, reduce the CC radius, and pad the MNI template \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o ${OutDir}/${projectName}Template_ -n 0 -i 5 -c 2 -j 16 -g .15 -m CC[3] -q 500x500x500x500x500x500x500x500x500x500x500x500x500x500x500x500x225x75x25,1e-6,10 -f 8x8x8x8x8x8x8x8x8x8x8x8x7x6x5x4x3x2x1 -s 8.057374066034377x7.6320909504467975x7.206734452718699x6.781290764178728x6.355742375591618x5.930066746813941x5.5042343571715975x5.078205771322212x4.651927085986457x4.225322606736783x3.798282560433022x3.370641399941647x2.942137020149432x2.5123277660148595x2.0804050381276458x1.6447045940431997x1.2011224087864498x0.735534255037358x0.0mm -z ${OutDir}/MNI-1x1x1Head_pad.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.21 >>> Utilize ants_generate_iterations.py, set up parallel computation, reduce the step size, reduce the CC radius, pad the MNI template, increase number of deformable stages (MISTAKE\
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" \
  -n 0 -i 5 -c 2 -j 16 -g .15 -m CC[3] -q 120x120x100x40 ${iterinfo} \
  -z ${OutDir}/MNI-1x1x1Head_pad.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.22 >>> Utilize ants_generate_iterations.py, set up parallel computation, reduce the step size, reduce the CC radius, pad the MNI template, increase number of deformable stages (MISTAKE) \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o "${OutDir}/${projectName}Template_" \
  -n 0 -i 5 -c 2 -j 16 -g .1 -m CC[2] -q 120x120x100x80 ${iterinfo} \
  -z ${OutDir}/MNI-1x1x1Head_pad.nii.gz ${OutDir}/tmp_subjlist.csv`

0.0.23 >>> Utilize ants_generate_iterations.py, set up parallel computation, reduce the step size, reduce the CC radius, and pad the MNI template \
Call: `antsMultivariateTemplateConstruction2.sh -d 3 -o /data/output/ExtraLongTemplate_ -n 0 -i 5 -c 2 -j 16 -g .15 -m CC[2] -q 500x500x500x500x500x500x500x500x500x500x500x500x500x500x500x500x225x75x25,1e-6,10 -f 8x8x8x8x8x8x8x8x8x8x8x8x7x6x5x4x3x2x1 -s 8.057374066034377x7.6320909504467975x7.206734452718699x6.781290764178728x6.355742375591618x5.930066746813941x5.5042343571715975x5.078205771322212x4.651927085986457x4.225322606736783x3.798282560433022x3.370641399941647x2.942137020149432x2.5123277660148595x2.0804050381276458x1.6447045940431997x1.2011224087864498x0.735534255037358x0.0mm -z /data/output/MNI-1x1x1Head_pad.nii.gz /data/output/tmp_subjlist.csv`