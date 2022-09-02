—----------------------------------------------------------------------
PathFinding
Attributes:
Private Transform target;
Private float movementSpeed;
Private bool following;

Methods:
	Public void SetTarget(Transform newTarget)
	Public void SetFollowing(bool newState)

—----------------------------------------------------------------------
Camera
	Attributes:
		Private Transform target
[SerializeField] private foat followSpeed, followSmoothing;
	Methods:
		Public void SetZoom(float zoomSpeed, targetZoom);
—----------------------------------------------------------------------

EnemyManager
	Attributes:
		Private PathFinding pathFinding;
		Private Shooting shooting;
		Private Damager damager;
		Private Damageable damageable;
		Private float shootRange;

	Methods:
		Private void Follow();
		Private void UnFollow();
		Private void Shoot();
—----------------------------------------------------------------------

PlayerManager
	Attributes:
		Private Shooting shooting;
		Private Damager damager;
		Private Damageable damageable;
		Private float shootRange;
	
	Methods:
		Private void Shoot();