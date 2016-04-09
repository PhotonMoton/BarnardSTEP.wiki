using UnityEngine;
using System.Collections;

public class CubeMove : MonoBehaviour {
	public float moveSpeed = 5f;
	Rigidbody2D rbody;
	Vector2 inputVector;


	// Use this for initialization
	void Start () {
		rbody = GetComponent<Rigidbody2D> ();
	}
	
	// Update is called once per frame
	void Update () {
		float jump = Input.GetButtonDown ("Jump") ? 1f : 0f;
		inputVector = new Vector2 (Input.GetAxis ("Horizontal"), jump);
	}

	void FixedUpdate(){
		float yVelocity = rbody.velocity.y;
		rbody.velocity = transform.TransformDirection (inputVector) * moveSpeed;
		rbody.velocity += new Vector2 (0f, yVelocity);
	}
}
