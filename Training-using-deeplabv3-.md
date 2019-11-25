## Installation

Install the publicly-distributed PyTorch(0.4.1) implementation of DeepLab-V3-Plus following the instructions at https://github.com/jfzhang95/pytorch-deeplab-xception/blob/master/README.md.


## Training

* Save images ("ptName_scan_slice_#.h5") and corresponding masks ("ptName_slice_#.h5") in HDF5 format with filenames to directories 'Train' and 'Train/Masks' respectively.

* To train on a new dataset

  * Configure your dataset path in mypath.py

  * Define no. classes, labels, and color map for encoding segmentation label images classes in dataloaders/utils.py

  * Add dataset name ("structName" in the example below) to the list of valid dataset arguments in train.py 

  * Sample code for training on the Pascal VOC 2012, SBD and Cityscapes datasets is available in the dataloaders/datasets directory. Modify a sample file to train on a new dataset by defining class structNameSegmentation as below. Methods_load_image(self, img_path and _load_mask(self, lbl_path) should be defined to read and pre-process (resize, normalize intensity etc) as needed. The method transform_tr(self, sample) should be modified to apply the required transformations for data augmentation. Mean and standard deviation computed on the training images should be provided for standardization.

  *  **Example**
``` python 
  class structNameSegmentation(data.Dataset):
    NUM_CLASSES = 5 #Define required no. of classes

    def __init__(self, args, root=Path.db_root_dir('structName'), split="Train"):

        self.root = root
        self.split = split
        self.args = args
        self.files = {}

        self.images_base = os.path.join(self.root, self.split)
        self.annotations_base = os.path.join(self.images_base, 'Masks/')

        self.files[split] = self.recursive_glob(rootdir=self.images_base, suffix='.h5')
        self.valid_classes = [0,1,2,3,4]
        self.class_names = ['background', 'str1', 'str2', 'str3', 'str4']

        self.ignore_index = 255 # Input label=255 is ignored when training
        self.class_map = dict(zip(self.valid_classes, range(self.NUM_CLASSES)))

        if not self.files[split]:
            raise Exception("No files for split=[%s] found in %s" % (split, self.images_base))

        print("Found %d %s images" % (len(self.files[split]), split))

def _make_img_gt_point_pair(self, index):

        img_path = self.files[self.split][index].rstrip()
        dataset_dir, fname = os.path.split(img_path)
        mask_fname = fname.replace("scan_", "")
        lbl_path = os.path.join(self.annotations_base, mask_fname)

        _img = self._load_image(img_path)
        _target = self._load_mask(lbl_path)

        return _img, _target, mask_fname

```

### Run training
 python train.py --workers <num_workers> --gpu-ids <list_gpu_ids> --backbone <backbone> --dataset structName --lr <learning_rate> epochs <num_epochs> --batch-size <batch_size> --crop-size <crop_size> --loss-type <loss_type> --momentum M --weight-decay M --checkname <checkpoint_name> --eval-interval 1 



