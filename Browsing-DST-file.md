
### open DST file
```bash
root -l DST.root
```

### load library and set alias to shorten cmd
```C++
gSystem->Load("libinterface_main.so"); // to use the interface functions
T->SetAlias("hit","DST.SQHitVector._vector"); // set alias
```

### example 1: draw DP hit wire pos vs. truth z
```C++
T->Draw("hit.get_pos():hit.get_truth_z()","hit.get_detector_id()>54&&Entry$==0","*");
```