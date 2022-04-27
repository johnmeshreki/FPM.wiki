### opts.mode = 'real'; 'Fourier'

* 'real': it outputs the high res complex Object -- output is a dark (black) image 
* 'fourier': is just an FT of the complex Object -- output is the concentric semi-parabola

### opts.display = 'full'; 'iter'
* 'full' : display 4 plots: abs(O), angle(O), abs(P), angle(P) ; O: Object, P:Pupil
* 'iter': when combined with `opts.saveIterResult`, it will save the intermediate iterations as separate images (of the 4 plots)

### opts.saveIterResult = 1;
* it saves figures (has to be activated with `opts.display = 'full'` for saving everything!)





 