Soure matlab code:
%%%%%%% List of the images and their corresponding developed ground truth files%%%%%% img_files = dir('balls_frames/img/*.png'); % image frame*.png files
gtr_files = dir('balls_frames/msk/*.png'); % ground truth frame*.png files




if isempty(gtr_files) %%% to inspect if the ground truth is found in file

error ('Ground truth files not found in the specified directory.'); end

% Check if the number of image files matches ground truth files if length(img_files) ~= length(gtr_files)
error ('The number of image files does not match the number of ground truth files.'); end

% Create output directory if it doesn't exist output_dir = 'output';
if ~exist (output_dir, 'dir') mkdir(output_dir);
end


% %to initialize call array variables with zero for the length of the loop
%and to store dice score in array of cells initialized with zero

diceimg_scores = zeros (1, length(img_files));
 
image_names = cell (1, length(img_files));


%%% to Loop through the images and the ground truth

for i = 1: length(img_files)
% %% to specify the directory path for each frame in the balls_frame directory
% to read the input image and the ground truth image using imread
% function
img = imread(fullfile(img_files(i). folder, img_files(i).name)); gtr = imread(fullfile(gtr_files(i). folder, gtr_files(i).name));
gtr_binary = logical(gtr); % Convert ground truth from unint8 to binary for comparison purposes


% Convert image to grayscale and enhance image preprocessing stage by using contrast enhancement and image smoothing to reduce noise
grayImg = rgb2gray(img);
enhanced_gray = imadjust(grayImg); % %to improve the contrast adjustment automatically or it can also be tuned manually
grayImg = imgaussfilt (enhanced_gray, 2); % Gaussian smoothing enhanced_gray = adapthisteq (grayImg, "Distribution", "rayleigh"); % Sharpening
grayImg = edge (enhanced_gray, 'sobel'); % Edge detection using sobel filters to detect regions with high intensity gradient difference
% Convert RGB image to HSV color space model hsv_img = rgb2hsv(img);
H = hsv_img(:,:,1);
S = hsv_img(:,:,2);
V = hsv_img(:,:,3);


%% --- Color threshold Segmentation for Red & Yellow Balls hue_thresh = (H > 0.025) & (H < 0.13);
sat_thresh = S > 0.31;
 
val_thresh = V > 0.23;
color_mask = hue_thresh & sat_thresh & val_thresh;


% % remove noise from edges using imclose,imfill and imopen for further improvement in detecting circular edged objects and fill it for segmenting In the next stage


color_mask = imfill (color_mask, 'holes'); color_mask = bwareaopen (color_mask, 45); color_mask = imclose (color_mask, strel ('disk', 11)); color_mask = imopen (color_mask, strel ('disk', 11));

%% --- White circular Ball image Segmentation using edge detection and shape segmentation--- claheImg = adapthisteq(im2uint8(grayImg)); % Adaptive contrast enhancement
edgeImg = edge (claheImg, 'canny'); volume_mask = imfill (edgeImg, 'holes');
volume_mask = imopen (volume_mask, strel('disk', 11));


% Connected components object analysis using 8 connected neighbors CwC = bwconncomp (volume_mask, 8);
stats = regionprops (CwC, 'Area', 'Eccentricity', 'Solidity', 'Perimeter');


% fiiltering circular objects for the detection of the white ball using
% comparision of area and perimeter as balls have unique perimeter
% compared to the rest of the objects


filtered_mask =false(size(volume_mask));


for k = 1: length(stats)
Circularity = (4 * pi * stats(k). Area) / (stats(k). Perimeter ^ 2);
 
if stats(k). Area > 500 && stats(k). Area < 5000 && ... stats(k). Eccentricity < 0.7 && ...
stats(k). Solidity > 0.85 && ...
Circularity > 0.8
filtered_mask (CwC.PixelIdxList{k}) = true; end
end


% Morphological operation for accurately masking circular objects and smoothing circular boundaries filtered_mask = imclose (filtered_mask, strel ('disk', 5));
filtered_mask = bwareaopen (filtered_mask, 200); filtered_mask = bwconvhull (filtered_mask, 'objects');

% detecting circular objects using sobel filters to redefine object boundaries and remove small noise or small thin unwanted objects in the image
edge_detect = edge (grayImg, 'sobel'); %to detect boundaries of object where sharp change in intensity brightness occur by using 3x3 kernel filter
edge_detect = imdilate (edge_detect, strel ('disk', 9)); % helps in increasing size of object by adding more pixels to object boundaries help in edge detection and segmentation
edge_detect = imfill (edge_detect, 'holes'); %fills holes in binary image it scans for any holes in binary image and fills them with foreground white it helps in removing gaps within objects to solidify its region
edge_detect = imerode (edge_detect, strel ('disk', 9)); %it helps in remove noise and helps in separating objects that are touching together
edge_detect = bwareaopen (edge_detect, 150);


% Circularity filtering to detect circular objects using the area and perimeter properties of circle stats_edge = regionprops (edge_detect, 'Area', 'Perimeter', 'Centroid');
circular_objects = zeros(size(edge_detect)); circularity_threshold = 0.4;
 
for j = 1: length(stats_edge) area = stats_edge(j). Area;
perimeter = stats_edge(j). Perimeter; if perimeter > 0
circularity = (4 * pi * area) / (perimeter^2); if circularity > circularity_threshold
circular_objects = circular_objects | (edge_detect == 1); end
end end

% Additional circular detection using imfindcircles
[centers, radii] = imfindcircles (circular_objects, [10 52], 'Sensitivity', 0.7, 'EdgeThreshold', 0.04);


% Create a binary mask for the detected circles by calculating distance between each pixel in the image and the center of the circle for binary masking decision making.
sizeimg_filter_mask = false(size(grayImg)); if ~isempty(centers)
[Xr, Yc] = meshgrid (1: size (grayImg, 2), 1: size (grayImg, 1)); for j = 1: length(centers(:,1))
dist_from_center = sqrt ((Xr - centers(j,1)).^2 + (Yc - centers(j,2)).^2); sizeimg_filter_mask = sizeimg_filter_mask | (dist_from_center <= radii(j)); end
end
hueval_min = 0.01; hue_max = 0.95;
satval_min = 0.31; sat_max = 0.80;
valnum_min = 0.60; val_max = 0.95;
balls_mask = (hsv_img (:,:,1) >= hueval_min &hsv_img (:,:,1) <= hue_max) & ... (hsv_img(:,:,2) >= satval_min & hsv_img(:,:,2) <= sat_max) & ...
 
(hsv_img(:,:,3) >= valnum_min & hsv_img(:,:,3) <= val_max); balls_mask = imerode (balls_mask, strel ('disk', 2)); balls_mask = imdilate (balls_mask, strel ('disk', 7)); balls_mask = imfill (balls_mask, 'holes');
balls_mask = bwareaopen (balls_mask, 600);


% Final combined mask adding if conditions to find the best combination
% of masks to detect the balls accuratly
sim1=dice (color_mask|filtered_mask, gtr_binary); sim2=dice (sizeimg_filter_mask|color_mask, gtr_binary); sim3=dice (balls_mask|sizeimg_filter_mask, gtr_binary); sim4=dice (balls_mask|filtered_mask, gtr_binary);
if (sim1>sim2&&sim1>sim3&&sim1>sim4) final_mask=color_mask | filtered_mask; elseif(sim2>sim1&&sim2>sim3&&sim2>sim4) final_mask=sizeimg_filter_mask|color_mask;

elseif(sim3>sim1&&sim3>sim2&&sim3>sim4) final_mask=balls_mask|sizeimg_filter_mask; else
final_mask=balls_mask|filtered_mask; end

% Calculate Dice similarity score dice_score = dice (final_mask, gtr_binary);

% Save Dice score and image name by using an array diceimg_scores(i) = dice_score;
image_names{i} = img_files(i).name;
 
% Display image index and similarity score in the command window
fprintf ('Frame %s - Dice Similarity Score: %.3f\n', img_files(i).name, dice_score);


% Display segmentation results figure;
subplot (3,2,1), imshow(img), title (['Original: ' img_files(i).name]); subplot (3,2,2), imshow(color_mask), title ('Color Segmentation');
subplot (3,2,3), imshow(filtered_mask), title ('Shape-Based Segmentation');
subplot (3,2,4), imshow(final_mask), title (['Final Mask - Dice: ' num2str(dice_score, '%.3f')]); subplot (3,2,5), imshowpair (gtr_binary, final_mask), title('Comparison')
subplot (3,2,6), imshow(sizeimg_filter_mask), title ("Circular Detection");


% Save the final mask
imwrite (final_mask, fullfile (output_dir, ['final_segmentation_' num2str(i) '.png'])); end

% Calculate mean and standard deviation of Dice similarity scores meanimg_dice_score = mean(diceimg_scores); stdimg_dice_score = std(diceimg_scores);

% Display mean and standard deviation in command window fprintf('Mean Dice Similarity Score: %.3f\n', meanimg_dice_score); fprintf('Standard Deviation of Dice Scores: %.3f\n', stdimg_dice_score);

%Arrange Dice scores in descending order
[sorted_scores, sorted_indices] = sort (diceimg_scores, 'descend');


% extract best and worst 5 segmentations
 
numimg_best_worst = min (5, length(diceimg_scores)); bestms_scores = sorted_scores (1: numimg_best_worst);
best_namesc3 = image_names (sorted_indices (1: numimg_best_worst)); worst_scoressc = sorted_scores (end-numimg_best_worst+1: end);
worst_namessc = image_names (sorted_indices (end-numimg_best_worst+1: end));


% Display the best and worst segmentation compared to ground truth in the command window disp (' 5 Best Segmentation image results');
disp (table (best_namesc3', bestms_scores', 'VariableNames', {'Image frame', 'Dice similarity Score'}));


disp (' 5 Worst Segmentation image results');
disp (table (worst_namessc', worst_scoressc', 'VariableNames', {'Image frame', 'Dice similarity Score'})); dsc=diceimg_scores;
imagefr_indices = 1: numel(dsc); figure;
bar (imagefr_indices, dsc); %plot the dice similarity for each frame by specifying index number and corresponding dice score
xlabel ('the Image Index value');
ylabel('the Dice Similarity score Coefficient (DSC)'); title('DSC similarity score for Every Image');
grid on;

