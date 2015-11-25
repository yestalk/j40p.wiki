* the `forward()`, `forward(int step)` of `CaptureManager` is unnecessary, try to remove it.
* the output mechanism of `HttpEvent` is underdesigned, try to redesign and implement.
    * it is involving `j40p.trans` which have not migrate to `TabFormHdl` support yet.
        * the `interface Ele` which refered by  `TabFormHdl Object createNode(ObjPath ancestors,Ele subject);` is overdesigned ...try to redesign.