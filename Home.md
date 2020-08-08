Welcome to the robot_assembler wiki!
# Robot control with Euslisp
```
$ emacs -nw
```
turn into terminal-mode with M-x shell, then launch `roseus`
```
$ roseus
```
ex) SAMPLE.l

- load SAMPL.l
```
(load "package://robot_assembler/sample/SAMPLE.l")
(load "package://robot_assembler/euslisp/aseembled-robot-interface.l")
# init robot, then, create *robot* and *ri*
(assembled-robot-init)
```

- visualize robot on IRT-viewer
```
(objects (list *robot*))
```

- move end-effector
```
(send *robot* :lleg :move-end-pos #f(0 0 10))
```

- solve IK
```
(send *robot* :lleg :inverse-kinematics target-coords)
```

- generate walking pattern
```
(send *robot* :gen-footstep-parameter :ratio 0.3)
(setq ret
    (send *robot* :calc-walk-pattern-from-footstep-list
        (send *robot* :go-pos-params->footstep-list
           100 30 45) ;;x[mm] y[mm] theta[deg]
        :debug-voew :no-message
        :default-step-height 10 ;;[mm]
        ))
(setq angle-list (mapcar #'(lambda (r) (cadr (memq :angle-vector r))) ret))
(send *ri* :angle-vector-sequence angle-list (make-list (length angle-list) :initial-element 100))
```