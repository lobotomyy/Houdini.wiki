# Quaternion

p@orient = quaternion(maketransform(@N,@up));

--

_or_

float angle = radians(chf('angle'))*rand(@ptnum+35431);

vector axis = normalize(chv('axis'));

vector4 rotation = quaternion(angle,axis);

p@orient = qmultiply(p@orient,rotation);


